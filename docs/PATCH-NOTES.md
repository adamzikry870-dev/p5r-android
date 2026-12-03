# Patch notes

## 2026-12-02 — Adreno 730: fix `vkEndCommandBuffer` crash on the first masked colour clear

Context and the full investigation: [CRASH-P5R-ADRENO730.md](CRASH-P5R-ADRENO730.md).

### Symptom

`SIGSEGV` in `vulkan.adreno.so` at `vkEndCommandBuffer`, called from `nx::nvn::submit_part` (`nvn_frames.cpp:407`),
while playing a 1080p anime cutscene. Fault address `0x810ffe6688`; the register that should hold the object
(`x9 = 0xb40000790ffe6690`) is a valid heap pointer, so the driver corrupted its own state.

The submit immediately before the crash was the first in the session to draw a **masked colour clear**
(`target 0, mask 0x8, 1920x1080`) — an alpha-only clear, replayed as a fullscreen triangle with
`colorWriteMask = 0x8`. `nvn/DEBUG.md` #52 notes that no test run had ever exercised a partial mask.

### Changes

1. **`runtime/src/nvn/nvn_mask_clear.cpp` — blend instead of a partial write mask.**
   A partial `VkPipelineColorBlendAttachmentState::colorWriteMask` is the state the driver died on. For the two masks
   a blend can express *exactly*:

   | NVN mask | Meaning | RGB | Alpha |
   |---|---|---|---|
   | `0x8` | alpha only | `src=ZERO, dst=ONE` (keep dest) | `src=ONE, dst=ZERO` (write clear value) |
   | `0x7` | colour only | `src=ONE, dst=ZERO` (write clear value) | `src=ZERO, dst=ONE` (keep dest) |

   the pipeline now sets `colorWriteMask = 0xF` and lets the blend preserve the other channels. Masks a blend cannot
   express (`0x1`, `0x2`, `0x4`, `0x9`, …) still use the old write-mask pipeline. The pipeline cache key gained a
   `blend` bit, so both variants can coexist.

   New switch: **`NX_MASK_CLEAR_WRITEMASK=1`** restores the old write-mask pipeline (bisecting). The
   `masked colour clears drawn` log line now ends with `blend` or `write mask`.

2. **`runtime/src/nvn/nvn_renderpass.cpp` — compare framebuffer keys by field, not `memcmp`.**
   `FramebufferKey` has a `uint32_t` tail after `VkImageView views[9]`, so `sizeof` includes 4 bytes of indeterminate
   padding. `std::memcmp(this, &o, sizeof *this)` therefore compared stack garbage: two keys for the same render pass,
   views and extent could compare unequal, so the same view was given a new framebuffer per pass. The crash trace shows
   it directly — passes `#93403`, `#93404` and `#93405` share render pass `0xb4000078f022f450` and view
   `0xb4000078e00e3750` at 1920x1080 but have three different framebuffers. Replaced with explicit `operator==` /
   `operator<` (the `views` array itself is always fully initialized, so `memcmp` on it alone is fine).

3. **`runtime/src/nvn/nvn_draw.cpp`, `nvn_clears.cpp`, `nvn_draw_state.h`, `platform_android.cpp` — last-commands ring
   in the crash report.**
   The crash report already lists the last 16 render passes (`log_recent_passes`), but a driver crash inside
   `vkEndCommandBuffer` names no command, and the pass list does not say what was recorded after the last pass began.
   A 64-entry ring now records, per command: pass begin (slot count, depth format, colour/depth target), pass end
   (reason), draw (slot count, indexed, fragment-shader hash prefix, colour target), masked clear (slot, mask) and
   clear attachments (slot, mask). It is dumped as `last replay commands` right after the pass list. Cost: a handful of
   stores per recorded command; no behaviour change.

### Not changed

- The all-channel fallback (`NX_CLEARS_NO_MASK=1`) and the HUD shader patch (`NX_OPAQUE_FS`, `NX_HUD_KEEP_ALPHA`) are
  untouched. If the crash survives this patch, those are the next switches to try — see the test matrix in
  `CRASH-P5R-ADRENO730.md`.
- `vkCmdClearAttachments` is still not scissored (`NX_CLEARS_SCISSOR` stays off); that is a separate, deliberate
  choice (DEBUG.md #52).

### Verifying

- The `masked colour clears drawn` line must now say `blend` (for `mask 0x8`) the first time a cutscene runs.
- The crash report must now contain a `last replay commands` block.
- Rollback without rebuilding: add `NX_MASK_CLEAR_WRITEMASK=1` to
  `/storage/emulated/0/Persona 5 Royal/config.txt` and restart the app.
