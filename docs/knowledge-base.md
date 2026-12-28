# Knowledge base

Dated, evidence-backed findings. Mark anything not directly verified as *unverified*.
Newest entries go at the top of each section.

## Right trackball port from Crosses 36 (2026-10-24)

- Reference repo behaviour: pointer on Base/Mouse, scroll on Lower, snipe (¼) on Raise, rotated 45° CCW. There it is
  done in a vendored DoctorWangWang driver; this repo uses efogdev's `pixart,pmw3610-efogtech` driver, which has no
  rotation/layer modes, so it is done with ZMK input processors instead (all in `config/crosses.keymap`).
- Chain: `trackball_central_listener` (shield; we override its `input-processors` to `<&zip_rotate_pointer>`) →
  rotate-plane processor device → our `rotated_pointer_listener` (`device = <&zip_rotate_pointer>`) whose base chain is
  the rate limiter and whose `layers` children override it: `lower_scroll` (`zip_xy_to_scroll_mapper`,
  `zip_scroll_scaler 1 2`) and `raise_snipe` (`zip_xy_scaler 1 4`). A matching child replaces the base chain, so each
  child repeats `zip_ble_report_rate_limit`.
- Module: `efogdev/zmk-input-processor-rotate-plane` pinned to `86901be` in `config/west.yml`; self-contained
  (`zmk_runtime_config` is optional, `ZRC_GET` falls back to the Kconfig default). It buffers X/Y until both arrive or
  1 ms elapses, rotates in float with remainders. An angle saved via its shell (`plane set`) persists in flash and would
  override the DT value — *unverified* whether any is stored (none was ever set).
- **Sign:** the module computes `x' = x·cos a − y·sin a`, the same matrix as the 36 repo's driver with
  `ROTATION_DEG = −a`. So `angle = <45>` here ≙ `CONFIG_PMW3610_ROTATION_DEG=-45` there. The base orientation here is
  `xy-swap` only (the 36 board uses `ORIENTATION_270` + `INVERT_X`), so *unverified on hardware* that the same sign
  gives "roll toward 10:30 → straight up". If it tilts the wrong way, change to `-45`.
- Scroll scaler `1 2` was copied from the left ball (CPI 600); the right ball is CPI 800 so it scrolls a bit faster,
  and direction (no `y-invert`) is *unverified*. Snipe ¼ matches the reference's 400/1600 CPI ratio.
- Verification: `scripts/local_build.sh` (zmk-build-arm:4.1) built both halves; right `zephyr.dts` contains
  `zip_rotate_pointer { angle = <0x2d>; }`, the listener children with layers 1/2, and `.config` has
  `CONFIG_ZMK_INPUT_PROCESSOR_ROTATE_PLANE=y`. Left half also builds (the rotate node and listener are
  present but idle there; `trackball_central_listener` is disabled on the left).
- `;` / `'`: the reference swapped them (`'` on an outer pinky key). Decision (user, 2026-10-24): not ported — this
  board has no outer column and `'` stays on the Base right pinky; `;` stays on the Mouse layer only. The 36 repo may
  be updated to match.
- Local docker build: `zmkfirmware/zmk-build-arm:4.1` (matches the ZMK workflow); `:stable` is the wrong Zephyr.
  Workspace ≈ 5 GB; `/` had 8 GB free afterwards.

## Layer scheme revision: LMouse/RMouse, unrotated Lower scroll (2026-10-24)

- User design: one scheme for split and unibody boards. Full table in `docs/hardware.md`. Decisions: Lower = vertical-only,
  **0° rotation, same on both balls** (usable from either hand); Lower is reachable from `Esc`, and via layer-taps on
  `C` and `,` (so either hand can scroll); `V` = LMouse (left-handed full mouse: left ball pointer at 45° CW, M1/M2/M3
  on left thumbs); `M` = RMouse (right pointer + right-thumb clicks, replaces `&lt LOWER M`); all other keys on those two
  layers are `&none`; the old Lower clicks became `&trans`. Left ball: Base unrotated vertical scroll, Raise
  horizontal-only scroll at 45° CW.
- Before 2026-10-24 the left ball had no rotation at all (peripheral ran mapper + scaler 1 2). Now the left half sends raw
  X/Y and the central does the rest, so **both halves must be flashed together**.
- Skipping rotation per layer: the rotator is its own device, so a `layers` child on the stage-1 listener with a
  scroll chain (no rotate) is final on that layer (a matching child replaces the base chain). Compiled OK (local build);
  right `zephyr.dts` shows `lower_vscroll` and the left listener's `lmouse_rotate`/`raise_rotate` children.
- Angle convention: user's "+45" for the left ball = clockwise = module −45 (mirror of the right ball's module +45).
- *Unverified on hardware:* scroll directions for the unrotated Lower (the two balls have different base orientation:
  both `xy-swap`, no inverts, but mounted mirrored), left-ball rotation sign, `&lt` timing on `C`/`V`/`,`/`M` (stock
  200 ms hold-preferred; mod-tap/layer-tap tuning is deferred), and BLE latency of raw left-ball X/Y.
- **Hardware test 1 (2026-10-24, run 40138705893) and fixes:** (a) LMouse pointer on the left ball was fully mirrored (down=up,
  left=right) → the left sensor reads both axes flipped vs the right ball, so `zip_rotate_left` is now `angle = <135>`
  (= −45 + 180); this also flips Raise's horizontal scroll (direction untested). (b) Unrotated vertical scroll was reversed on
  both balls → `zip_scroll_transform INPUT_TRANSFORM_Y_INVERT` after the mapper (right Lower child, left base chain; user
  chose "both balls, everywhere"). (c) On RMouse the *right ball scrolled* instead of acting as a pointer. Cause not found:
  `layers = <LOWER>` matches only layer 1 (source: `input_listener.c` `filter_with_input_config` tests every mask bit
  with `zmk_keymap_layer_active`, first matching child wins). Mitigation: explicit `mouse_pointer` child (`layers = <LMOUSE RMOUSE>`,
  rotate) placed before `lower_vscroll`. Suspects if it persists: Lower also active (e.g. a layer-tap on `,`/`C`
  triggering under the resting finger), or a stale ZMK Studio keymap in flash still binding `M` to Lower
  (`Restore Stock Settings` has never been run — see plan Phase 1). A read-only Studio dump would settle the latter.
- **Hardware test 2 (2026-10-25, after fixes + Restore Stock Settings):** LMouse pointer, RMouse pointer/buttons, right-ball
  Lower scroll and left-ball Raise horizontal scroll all correct. The stale-Studio theory was confirmed: Studio showed `M` as
  `Layer-Tap Lower` while the firmware has `&lt RMOUSE M` (other keys were correct); cleared by *Restore Stock Settings*.
  Left-ball plain vertical scroll (Base/Lower/Mouse/RMouse) was still inverted → the Y-invert added in test 1 is **removed
  from the left chain** (only the right Lower child inverts). Consistent with the left sensor reading both axes flipped
  (the 135° rotation); the user's earlier "both balls reversed" report was measured before that fix.
- **LMouse/RMouse key content (2026-10-25):** RMouse = left half of the Mouse layer (Home/↑/End, ←/↓/→, MCLK/RCLK/LCLK on
  cols 1–3) with `BT_SEL` and `LALT` replaced by `&none` so Bluetooth profiles can't change by accident; LMouse = same
  cluster on the right half (cols 6–8: index finger = ←/Home/LCLK, clicks LCLK/RCLK/MCLK) — arrows not mirrored, clicks
  mirrored (M1 under the index finger). PgUp/PgDn (col 5, right half) and Studio unlock are not on either layer.
  Modifiers (plain `&kp`, not mod-taps): LMouse right thumbs = LCTRL (leftmost, pos 33), LSHFT (middle, pos 34);
  RMouse left thumbs = LSHFT (pos 31, same place as on Base/Mouse), LCTRL (pos 32), for ctrl/shift-click.
- **Raise/Lower rework (2026-10-25):** the Raise "+" key was `&kp LS(KP_PLUS)` = Left Shift + *keypad* plus (compiled
  `0x2070057`; no Ctrl). Apps (browsers, viewers, maps) treat the keypad key as a zoom command, hence the user's "zoom
  instead of plus". Now `&kp PLUS` (Shift+`=`, typed plus). Raise left row 2 cols 1–3 are now MCLK/RCLK/LCLK (same place as
  Mouse); Prev/Play-Pause/Next moved to Lower row 1 cols 1–3 above vol−/mute/vol+ as plain keys, replacing Lower's ← ↓ →
  (user choice; arrows remain on Mouse/LMouse/RMouse). Hardware test of the previous flash (eab86df: scroll fix,
  free-hand clusters, thumb modifiers) passed (user, 2026-10-25).
- **Layer-tap swap (2026-10-25):** user swapped the pairs so the pointer layers sit on the outer keys:
  `C` = LMouse, `V` = Lower, `M` = Lower, `,` = RMouse (earlier entries above describe the previous V/M/C/`,` assignment).
- **Scroll from the mouse layers (2026-10-25):** hold `C` then `V` (LMouse + Lower) or `,` then `M` (RMouse + Lower) to
  scroll. Needs three things: `&mo LOWER` at the V position on LMouse and the M position on RMouse (those layers are
  `&none` elsewhere); `lower_scroll` child listed *before* `lmouse_rotate` on the left listener; and `lower_vscroll`
  now listed before `mouse_pointer` on the right stage-1 listener (first match wins; this reverses the earlier
  robustness ordering). ZMK resolves key bindings from the highest active layer index down, so LMouse (4)/RMouse (5)
  bindings still win over Lower (1) and the clicks keep working while scrolling.
- Gotcha: on LMouse/RMouse nothing else works (no Raise/Mouse thumbs), by design.

## Device & Studio RPC

- **2026-10-10** — Right half enumerates as `/dev/ttyACM0`
  (`/dev/serial/by-id/usb-ZMK_Project_Crosses_BT_<serial>-if00`), name `Crosses BT`.
  The user is in the `dialout` group, so no sudo needed.
- **2026-10-10** — Device reports Studio lock state `LOCKED` after boot even though the shield sets
  `CONFIG_ZMK_STUDIO_LOCKING=n`; pressing `&studio_unlock` (Mouse layer, N position) unlocks it.
  Keymap RPCs fail while locked. *(Why locking is still active is unverified — the user conf/build flags may win.)*
- **2026-10-10** — `zmk-studio-cli` (electronicmaterialsoffice, commit `3b3bce0`) reads only the first frame
  after a request, so `keymap get-keymap` printed nothing (a notification arrived first). Our
  `scripts/studio_dump.py` loops past notifications and matches `request_id`.
- **2026-10-10** — Studio keymap had 54 binding slots per layer (largest physical layout), active layout
  index 2 = "36 Key"; the first 36 slots map 1:1 to `config/crosses.keymap` order. Slots 36–53 are empty.
- **2026-10-10** — Behavior IDs on this firmware (from `list_all_behaviors`): 1 Mouse Key Press, 2 mouse_move,
  3 mouse_scroll, 4 None, 5 Key Press, 6 auto_shift (custom `&as`), 7 Bootloader, 8 Caps Word,
  9 External Power, 10 Grave/Escape, 11 Key Repeat, 12 Key Toggle, 13 Mod-Tap, 14 Output Selection,
  15 Polling rate (`rrl` from the shield), 16 Sticky Key, 17 Momentary Layer, 18 Sticky Layer, 19 Reset,
  20 To Layer, 21 Toggle Layer, 22 Bluetooth, 23 Layer-Tap, 24 Studio Unlock, 25 Transparent.
  IDs are firmware-specific; the converter maps by display name.
- **2026-10-10** — HID usage encoding in Studio params: `(implicit_mods << 24) | (page << 16) | id`;
  e.g. `0x0207001E` = `LS(N1)`.
- **Combos are not visible over Studio RPC.** The Q+W→Esc combo was removed from the keymap on 2026-10-24; the
  device keeps the old one until flashed. The J+K→Esc (2026-10-27) and D+F→Esc (2026-10-28) combos likewise only exists in the keymap file.

## Keymap oddities (carried over verbatim from Studio, 2026-10-10)

Kept as-is so the codified keymap matches the device; review in Phase 2.

- Base: stock `&mt` (hold-preferred, 200 ms) on Z/X/./`/` and thumbs — the likely cause of missed letters
  when typing fast.
- Lower: top row starts `LS(N1)` (`!`) and ends `LS(N5)` (`%`) around Home/Up/End; middle row `N1` … `N5`;
  F-key block is `F1 F2 F3 F4 / F4 F5 F7 F11 / F1 F2 F3 F12` (duplicates, no F6/F8/F9/F10).
- Raise: ~~`LS(KP_PLUS)`~~ (fixed 2026-10-25, see below); ~~`LS(C_PP)` / `LS(C_NEXT)` (shift + media keys)~~ (moved to Lower as plain keys);
  `&bt BT_CLR` on the G position.
- Mouse: BT profiles 0–4 on the outer left columns; Home/arrows/End duplicated from Lower.

## Tooling & environment (dev machine, NixOS)

- **2026-10-10** — No python/node on PATH by default; use `nix shell nixpkgs#python3 nixpkgs#uv -c …` until
  the system-config change (uv, python3, keymap-drawer, jq) is deployed. uv-managed Python downloads fail on
  NixOS (stub-ld) — set `UV_PYTHON_DOWNLOADS=never`.
- **2026-10-10** — `raw.githubusercontent.com` is unreachable from agent sessions on the dev machine (curl → 000),
  but `gh api` works. keymap-drawer glyphs can be pre-seeded into
  `$XDG_CACHE_HOME/keymap-drawer/glyphs/mdi:<name>.svg` from
  `gh api repos/Templarian/MaterialDesign-SVG/contents/svg/<name>.svg --jq .content | base64 -d`.
  Point `XDG_CACHE_HOME` at the repo's `.cache/` **only for the keymap binary**, not `nix shell` (nix would
  dump ~70 MB of its own cache there).
- **2026-10-10** — `rsvg-convert` drops text in keymap-drawer SVGs and `resvg` drops glyph `<use>`s; the SVG
  itself is fine (GitHub/browsers render both). Use a browser to eyeball renders.
- **2026-10-10** — keymap-drawer can't combine glyph modifiers with keys (`$$mdi:…$$+$$mdi:…$$` fails to
  fetch); `modifier_fn_map` uses plain-text `⇧` and common shifted symbols are in `raw_binding_map`.
- **2026-10-10** — Docker 29 available (user in `docker` group) but `/` has ~8 GB free and no ZMK images
  pulled; CI is the default build path.

## Upstream relationships

- `upstream` remote = `HeeTuic/zmk-for-crosses35-dual`; its CI was green (last runs ~June 2026) with the same
  `build.yaml` (`board: nice_nano`, Studio on right).
- `HeeTuic/zmk-for-crosses` (single-trackball, branch `35`) is the source of the README content, the
  keymap-drawer workflow, and a different BLE tuning in `config/crosses.conf` (bigger BT buffers,
  `ZMK_BLE_EXPERIMENTAL_CONN`, `BT_PERIPHERAL_PREF_MAX_INT=9`, latency 2) — useful comparison for Phase 4.

## Scroll too fast on Linux: smooth scrolling / Resolution Multiplier (2026-10-26)

- Symptom: trackball scroll fine on Windows, ~16x too fast on GNOME (osprey, BLE).
- Cause (verified): the shield's `crosses.conf`/`crosses_{left,right}.conf` set
  `ZMK_POINTING_SMOOTH_SCROLLING=y`, so the HID descriptor advertises a Resolution Multiplier
  (logical 0..15, physical 1..16) for wheel and AC Pan. ZMK does not scale its scroll output by it; the
  host does. Windows sets 16 (1 unit = 1/16 notch). On Linux, BlueZ logged
  `hog-lib.c:set_report_cb() Error setting Report value: Encryption required before read/write`, the
  kernel fell back to multiplier 1, and `evtest` showed `REL_WHEEL_HI_RES` 120 per unit (= full notch).
  GNOME/libinput have no scroll-speed knob that could compensate.
- Fix: `CONFIG_ZMK_POINTING_SMOOTH_SCROLLING=n` in our `config/crosses.conf` (applied after the shield
  confs) and every `zip_scroll_scaler 1 2` → `1 32` (old 1/2 × Windows' 1/16 = same Windows speed).
  The scaler has `track-remainders`, so slow rolls still accumulate. Trade-off: scrolling is now
  per-notch (not pixel-smooth) on Windows too. Flashed (right half) 2026-10-26; speed confirmed good on GNOME.

## Local build: Studio USB transport needs `-DSNIPPET` (2026-10-27)

- `scripts/local_build.sh` passed `-Dsnippet=studio-rpc-usb-uart`; Zephyr only reads `SNIPPET`, so the
  snippet was silently dropped (`CACHED_SNIPPET` empty in `CMakeCache.txt`). The flashed right half had
  `ZMK_STUDIO=y` but only the BLE transport: no `/dev/ttyACM*`, zmk.studio couldn't connect over USB.
  Fixed to `-DSNIPPET=`, and the script now always builds pristine (`west build -p always`): Zephyr
  ignores a snippet change in an existing build dir ("must be cleaned pristinely when changing snippet"). Before flashing a local right-half build, check
  `.west-workspace/build/right/zephyr/.config` has `CONFIG_ZMK_STUDIO_TRANSPORT_UART=y`; CI builds
  (`build.yaml`) were never affected.

## BLE profile switching and range flapping (2026-11-26)

How ZMK (pinned `ac7f75b8`) behaves, read from `app/src/ble.c`:

- `&bt BT_SEL n` only changes the active profile; it does **not** disconnect the previous host. Reports go only to the
  active profile's link, but the old host still sees a connected keyboard (iOS then hides its on-screen keyboard).
- Whenever the active profile isn't connected, the keyboard advertises connectable to *anyone* (directed advertising
  is commented out upstream), so any bonded host can reconnect, selected or not. The keyboard never reconnects itself.
- Symptom 1 (iPhone still "connected" after switching): fixed by the `bt_sel_0..4` macros in `crosses.keymap`
  (`BT_SEL n` + `BT_DISC` for the other four). Tradeoff: switching back waits for the host to reconnect; to roll
  back, point the four `&bt_sel_N` bindings (Lower: 3/4, Mouse: 0/1/2) back at `&bt BT_SEL N`. Not sticky: while the
  active host is away, a bonded phone can still reconnect. A real fix needs a ZMK patch (filter accept list).
- Symptom 2 (osprey connect/disconnect loop out of range): link drops at the 4 s supervision timeout, the keyboard
  re-advertises, BlueZ reconnects, repeat. The shield sets `BT_CTLR_PHY_2M=y`, overriding the default-off from
  `ZMK_BLE_EXPERIMENTAL_CONN`; 2M has less range, so `config/crosses.conf` now sets it to `n` (verified in the
  resolved `.config` of both halves).
- Other ideas, untried: `BT_DISC` / sleep when leaving the room, a longer `BT_PERIPHERAL_PREF_TIMEOUT`, BlueZ tuning
  on osprey. Whether `BT_CTLR_TX_PWR_DYNAMIC_CONTROL` lowers real TX power is unverified.
- Hardware result: *pending*. Studio-saved bindings override these keymap edits; run *Restore Stock Settings* after
  flashing.

## Decision log

- **2026-10-10** — Keymap exported from Studio and codified verbatim (no "fixes") so the first flash is a
  no-op for typing behaviour; changes come in later phases.
- **2026-10-10** — Phase order: features (typing, pointing) before connectivity work; the keyboard is
  stable enough day-to-day (user decision).
- **2026-10-10** — ZMK tooling installed system-wide via the user's NixOS config rather than a repo devShell
  (user decision).
- **2026-12-28** — The Mouse layer is now called Nav (user decision), because it mostly holds arrows, paging and brackets. Only
  the name changed; LMouse and RMouse keep theirs. Earlier entries still say Mouse.
