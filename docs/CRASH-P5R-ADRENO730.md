# P5R on Adreno 730: the `vkEndCommandBuffer` crash — start here

A single-file briefing for whoever (or whatever) picks this up next. It records what the crash is, how it was
symbolized, how to reproduce and bisect it **without rebuilding**, and what was changed.

Patch note: [PATCH-NOTES.md](PATCH-NOTES.md). Existing NVN debugging log: [nvn/DEBUG.md](nvn/DEBUG.md).

---

## TL;DR

- **Crash:** `SIGSEGV` (`SEGV_MAPERR`, fault `0x810ffe6688`) inside the Adreno driver's `vkEndCommandBuffer`, called
  from `nx::nvn::submit_part` (`nvn_frames.cpp:407`) — i.e. the driver dies finalising a normal submit, not in the
  guest game and not at a chunk split.
- **Trigger:** the first **masked (alpha-only) colour clear** in the session — `target 0, mask 0x8, 1920x1080`. It is
  drawn as a fullscreen triangle with `colorWriteMask = 0x8`, a code path `nvn/DEBUG.md` #52 flags as never tested.
  It fires in the 1080p **anime cutscene** path (VP9 movie + HUD), which matches upstream "crash in anime cutscene"
  reports (#281, #262).
- **Fix in this tree:** the masked clear now uses **blend factors** instead of a partial `colorWriteMask` for the two
  masks a blend can express exactly (`0x8` alpha-only, `0x7` colour-only). Other masks keep the old path.
  `NX_MASK_CLEAR_WRITEMASK=1` restores the old pipeline for bisecting.
- **Also fixed:** `FramebufferKey` was compared with `memcmp` over a struct with indeterminate padding, so the same
  view got a fresh framebuffer per pass (visible in the crash trace as `#93403/#93404/#93405`: same pass, same view,
  same extent, three different framebuffers).
- **Also added:** a 64-entry ring of the last replay commands, dumped in the crash report next to the render-pass
  list. The next crash will name the command the driver died after.

---

## 1. Reproducing

- Device: POCO F5 (`mondrian`), Adreno 730, Android 15, Vulkan 1.1 driver `0615.95`, 10.9 GB RAM.
- Settings that were in effect: **docked** (`NX_HANDHELD` unset → 1080p), `NX_PIPELINED` default 6 submits in flight,
  `NX_SUBMIT_CHUNK_DRAWS=150`, render pass objects forced on (Vulkan 1.1 has no dynamic rendering).
- Path: play until an **anime cutscene** (the log that crashed had just entered a field scene and started a 1920x1080
  VP9 movie). The crash happens a few seconds into the cutscene, on the replay thread.

The crash is *not* deterministic in time — it needs the first masked clear to line up with a submit, so retry if the
first cutscene survives.

---

## 2. Bisecting without rebuilding: `config.txt`

`runtime/src/platform_android.cpp` (`android_main`) reads **`config.txt` from the game data root** and applies every
`NX_*` line with `setenv(..., overwrite=1)` **before** the game starts:

```
/storage/emulated/0/Persona 5 Royal/config.txt
```

`games/p5r/game.cpp` uses `setenv(..., 0)`, so `config.txt` wins over the baked-in defaults. A **full app restart** is
needed (values are read once).

Two gotchas:

1. Some switches are **presence-based** (`getenv(...) != nullptr`), so `=0` still *enables* them. Delete the line to
   turn them off: `NX_CLEARS_NO_MASK`, `NX_EAGER_CLEARS`, `NX_CLEARS_SCISSOR`, `NX_PIPELINED_NO_SPLIT`.
2. Value-based switches are safe to set to `0`: `NX_PIPELINED`, `NX_SUBMIT_CHUNK_DRAWS`, `NX_HUD_KEEP_ALPHA`,
   `NX_MASK_CLEAR_WRITEMASK`, and `NX_OPAQUE_FS=` (empty disables the HUD SPIR-V patch).

### Test matrix (one restart per row)

| # | `config.txt` | Proves |
|---|---|---|
| 1 | `NX_CLEARS_NO_MASK=1` | Removes the masked-clear **draw** (falls back to `vkCmdClearAttachments`, all channels — RGB will look wrong, expected). No crash ⇒ the masked clear is the trigger. |
| 2 | `NX_OPAQUE_FS=`<br>`NX_HUD_KEEP_ALPHA=0` | Removes the HUD SPIR-V patch (`shader 21835d19dd86fcec`) and the HUD alpha handling. No crash ⇒ the shader patch is the trigger. |
| 3 | both of the above | Only if 1 and 2 each still crash. |
| 4 | `NX_PIPELINED=0` | Synchronous submits (1 in flight, no 14-slot recycling). No crash ⇒ slot/pool lifetime, not the clear. |
| 5 | `NX_SUBMIT_CHUNK_DRAWS=0` | Low priority: the crashing log shows **0 splits**, so the chunking path was not used. |

Run 1 first. If this build (blend path) already fixes it, run 1 as a *regression* check: it should still not crash.

---

## 3. Symbolizing a new crash

The CI workflow (`.github/workflows/build-p5r-android.yml`) uploads **`p5r-libp5r-unstripped`** next to
`p5r-apk-nce`. The stripped and unstripped libs are built from the same objects, so offsets map directly.

1. Get the run's artifacts (needs auth; the repo's stored git credential works):
   `GET /repos/<owner>/p5r-android/actions/runs/<id>/artifacts` → download `p5r-libp5r-unstripped` and `p5r-apk-nce`.
2. Confirm the pair matches: `readelf -n lib/arm64-v8a/libp5r.so` BuildId must equal the unstripped lib's, and the
   `.text` SHA-256 must match.
3. Map each host backtrace offset with the `.symtab` of the unstripped lib (`STT_FUNC`, nearest `st_value <= addr`).

For the reference crash (BuildId `2fd7a263314ecf9242d0b9f5e6631be00b8e9ec3`,
`.text` SHA-256 `c4df25bc990f6a493fefddc9ff5b1eb694c44cbe86bae1d037aa295d837c95b1`):

```
0x1a92ac  nx::nvn::(anonymous)::submit_part(VkCommandBuffer_T*, VkFence_T*, VkSemaphore_T*, VkSemaphore_T*)+0xa8
          → p_vkEndCommandBuffer(cb)   nvn_frames.cpp:407
0x1a8924  nx::nvn::frame_submit(...)+0xfc
0x19fcb4  nx::nvn::gpu_submit(...)+0x3c0
0x17d970  QueueSubmitCommands(CPU&)::$_0+0xc0
0x18f684  nx::nvn::worker_run(...)+0xc8
0x17a10c  nx::nvn::(anonymous)::QueueSubmitCommands(CPU&)+0x448
0xffba0   nx::hle_invoke(CPU&, unsigned long)+0xac
0x23aa30  nce_dispatch+0x20
```

The register dump is informative: `x9 = 0xb40000790ffe6690` and the fault address `0x810ffe6688` is `x9 - 8` with the
high 32 bits replaced by `0x81`. A valid heap pointer in `x9`, a corrupted high half in the fault — driver-internal
corruption, not a guest pointer.

---

## 4. What the crashing log showed

From `p5r-log(3).txt` (`nx.log.prev` section):

```
nvn: 1 masked colour clears drawn (this one: target 0, mask 0x8, 1920x1080 at 0,0)
nvn/vk: shader 21835d19dd86fcec: alpha >= 1 tests take 0.9 as opaque
CRASH: signal 11, fault address 0x810ffe6688
```

Both lines are **first-occurrence** logs, in the same submit, in that order: the masked clear is recorded first, then
the HUD pipeline with the patched shader is created, then `vkEndCommandBuffer` dies. Earlier logs (1, 2) never reached
the masked clear, which is why only log 3 crashes.

Last render passes begun:

```
#93407 rp … fb … views …39dd00 0x0: 2 slots (37 0 0 0), 1 attachments, depth 0, 1920x1080, loads 2 0 0 0
#93408 rp … fb … views …39dd00 …19f0d0: 2 slots (37 0 0 0), 2 attachments, depth 130, 1920x1080, loads 1 0 1 1
#93409 rp … fb … views …e3750  …19f0d0: 2 slots (37 0 0 0), 2 attachments, depth 130, 1920x1080, loads 1 0 1 1
```

`#93402`–`#93405` are the 1-attachment, 2-slot (`37` = `R8G8B8A8_UNORM`, slot 1 `VK_ATTACHMENT_UNUSED`) 1080p passes
the masked clear runs in. Note `#93403/#93404/#93405` share the view `…e3750` but have **three different framebuffers**
— the `FramebufferKey` padding bug.

---

## 5. Why the masked clear exists

NVN's `ClearColor(index, rgba, mask)` writes only the channels in `mask`. `vkCmdClearAttachments` writes all of them,
and `vkCmdClearImage` has no per-channel aspect. So a masked clear is replayed as a fullscreen triangle inside the open
pass, with the colour in a push constant and `colorWriteMask = mask` (`nvn_mask_clear.cpp`, GLITCH-PLAN G6).
`NX_CLEARS_NO_MASK=1` restores the old all-channel clear (RGB is destroyed; that is the G6 glitch, not a regression to
ship).

---

## 6. If it still crashes

1. Run the matrix above and read the **new** `last replay commands` section — it names the last 64 recorded commands
   (pass begin/end, draw with fragment-shader hash, masked clear, clear attachments).
2. Build with the Vulkan validation layer (the release build has none) to get the actual VUID.
3. If the HUD patch is implicated, validate the rewritten SPIR-V with `spirv-val` and gate `NX_OPAQUE_FS` off on Adreno
   7xx.
4. If pipelining is implicated (`NX_PIPELINED=0` fixes it), audit `retire_oldest` / `frame_begin` / `free_retired_images`
   and the `g_reusable` image cache.

---

## 7. Building and installing

- CI: `.github/workflows/build-p5r-android.yml`, on push to `main` and `workflow_dispatch`. A push from a
  scripted/automated session may not create a run; dispatch it explicitly with
  `POST /repos/<owner>/p5r-android/actions/workflows/build-p5r-android.yml/dispatches` and `{"ref":"main"}`.
- Artifacts: **`p5r-apk-nce`** (`private/p5r/apk_nce/p5r.apk`) and **`p5r-libp5r-unstripped`**
  (`private/p5r/ba_nce/libp5r.so`). Keep the unstripped lib from the *same run*: it is what maps the crash's
  offsets (section 3).
- **Signing:** the workflow uses the `P5R_KEYSTORE_*` secrets if they are set; otherwise it generates a **fresh
  debug keystore on every run**. A fresh key means the APK will not install over an earlier build
  (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`). Uninstall first with `adb uninstall io.github.p5rrecomp`; the game data
  in `/storage/emulated/0/Persona 5 Royal/` lives outside the app and stays. To make builds install over each
  other, set `P5R_KEYSTORE_BASE64`, `P5R_KEYSTORE_PASSWORD`, `P5R_KEY_ALIAS` and `P5R_KEY_PASSWORD` once as
  repository secrets.
- A full build is roughly 5 minutes on the runner (dependencies ~2, APK ~1).

---

## 8. Files that matter

| File | What |
|---|---|
| `runtime/src/nvn/nvn_mask_clear.cpp` | the masked clear: pipeline, blend/write-mask, the draw |
| `runtime/src/nvn/nvn_clears.cpp` | when a clear is a loadOp, scissored, masked, or in-pass |
| `runtime/src/nvn/nvn_renderpass.cpp` | render pass + framebuffer caches, `log_recent_passes` |
| `runtime/src/nvn/nvn_draw.cpp` | `begin_rendering`, `pass_mark_written`, `trace_cmd` / `log_recent_commands` |
| `runtime/src/nvn/nvn_frames.cpp` | `submit_part` (the crash site), pipelining, slots |
| `runtime/src/nvn/nvn_spirv_patch.cpp` | `NX_OPAQUE_FS` / `opaque_threshold` |
| `runtime/src/platform_android.cpp` | `config.txt` → env, crash handler |
| `games/p5r/game.cpp` | the per-game `NX_*` defaults |
