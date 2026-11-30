# OBSBOT Tiny 2 / Tiny 3 — Linux control protocol notes

Unless a section says otherwise, everything in this document was verified
against a real OBSBOT Tiny 3 Lite
(USB `3564:ff04`, firmware `bcdDevice 0510`) unless marked otherwise.
Dead ends are documented too — they save the next person hours.

## Device identification

| Field | Value |
|---|---|
| USB ID | `3564:ff04` (Remo Tech Co., Ltd.) |
| Product string | `OBSBOT Tiny 3 Lite` |
| bcdDevice (fw rev) | `0510` |
| Device class | `EF` (miscellaneous / interface association) |
| Stable video node | `/dev/v4l/by-id/usb-Remo_Tech_Co.__Ltd._OBSBOT_Tiny_3_Lite-video-index0` |

Numeric `/dev/videoN` shifts on re-enumeration — never hardcode it.

## Other models and multiple cameras

| Model | USB ID | Product string | Notes |
|---|---|---|---|
| Tiny 3 Lite | `3564:ff04` | `OBSBOT Tiny 3 Lite` | Reference unit for this document |
| Tiny 3 | `3564:ff02` | `OBSBOT Tiny 3` | Same node layout and XU; every command verified except tracking speed and the four framing modes (unsupported) |
| Tiny 2 | `3564:fef8` | `OBSBOT Tiny 2` | Origin of the V3 protocol; every command verified |

Model differences handled in code:

- **Hand tracking readback.** The Tiny 2 reports hand tracking as AI category
  `6` at status byte `0x18`, although the SET TLV uses category `3`
  (observed by Tiny4Linux). Both decode to `hand`.
- **Gimbal range.** Pan/tilt limits are read with `VIDIOC_QUERYCTRL` instead of
  assuming the Tiny 3 Lite's ±130°/±90°.

Cross-reference: [brendanwelsh/obsbot-tiny3-protocol](https://github.com/brendanwelsh/obsbot-tiny3-protocol)
(MIT) measured a Tiny 3 on Windows using the V3 *frame* opcodes. Its findings
that matter here:

- **Tracking speed** (`AI_SET_TRACK_MODE` `0x0CC4`) is ACKed and ignored on the
  Tiny 3 — reachable only through OBSBOT Center (OSC). Matches our probe: no
  status byte follows it, so it is marked unsupported on the Tiny 3.
- **AI modes were renumbered on the Tiny 3** for `AI_SET_AI_WORK_MODE` `0x0284`
  (0 single, 1 group, 2 voice, 3 desk, 4 hand, 5 whiteboard), and the
  framing sub-modes (upper body, close-up, headless, lower body) are Auto Zoom
  options it could not reach over USB. This project sets AI mode through the
  selector-6 TLV `0x16` instead, a different path that repo did not test; the
  Tiny 3 echoes every TLV mode in status bytes `0x18`/`0x1c`, but an echo is
  not proof of effect. **Checked visually on a Tiny 3:** normal, group, hand,
  whiteboard and desk work through the TLV; upper body, close-up, headless and
  lower body are echoed but change nothing — consistent with them being Auto
  Zoom options there. They are marked unsupported on the Tiny 3 (and the Tiny
  3 Lite, whose earlier "verification" was status echo only). All modes work
  on the Tiny 2.
- **FOV**: that repo found no setter. TLV `0x04` works here, confirmed by
  status byte `0x11` and visually.
- **Gotchas** it reports for the Tiny 3: UVC zoom can drift back or be
  overridden while tracking or asleep; a single wake does not always take
  (this project confirms wake by readback and the guard retries); the gain
  control's firmware default is near-black; preset *writes* to the camera's
  own slots are discarded (presets here are stored by tinyctl).
- It lists the Tiny 3 as `3564:fef8`; on the hardware tested for this project
  `fef8` is the Tiny 2 and `ff02` the Tiny 3.

### On-camera presets and power-on position

> **Power-on write re-enabled (copy + exact readback).** `tinyctl preset
> power-on N` writes `AI_SET_GIM_BOOT_POS` with the slot index in field 0 and
> the slot's pose, then `AI_SET_BOOT_PRESETS_ACTIONS` with the slot's 40-byte
> actions record unchanged, and requires `0x3884`/`0x3E84` to read back the
> same slot, pose and bytes. **Confirmed on a Tiny 2**: after a replug the
> camera came up at the preset's pose in its tracking mode, speed and colours.
> Preset save/delete and the boot-pose reset stay disabled.
>
> **Writes disabled.** While ADD/UPDATE/DELETE and `AI_SET_GIM_BOOT_POS`
> were being tested on a Tiny 2, the camera began zeroing contrast,
> saturation and sharpness whenever Desk mode is on — on Windows as well, so
> it is stored in the camera — and then stopped confirming any tracking mode.
> lxman's own spec lists the five preset SET encoders (and the empty-payload
> `AI_RST_GIM_BOOT_POS`) as **unaudited**: derived from disassembly, never
> verified by readback. Only `AI_SET_GIM_BOOT_POS` (24 B) was hardware
> confirmed there. Treat every write below as unverified and potentially
> harmful; tinyctl refuses them. Note that uvcvideo caches those controls, so
> `v4l2-ctl` keeps reporting the last written values while the image is grey.

From [lxman/obsbot-mcp](https://github.com/lxman/obsbot-mcp) (MIT). The read
path is documented there as verified on the Tiny 2; the write encoders are
not. The Tiny 3 reportedly discards preset
*writes* (brendanwelsh/obsbot-tiny3-protocol) but recalls Center-made ones.

- **Read**: flat XU selector `0x0C` returns `[count, slot idx…]`; echo those
  exact bytes back with SET_CUR to reset the cursor, then GET selector `0x0D`
  `count` times. Entry: status u8 (`0` valid, `2` end, `3` empty store), slot
  idx u8 (0-based), pad u16, pitch i16 and yaw i16 (1/100°), zoom u16 (1/100
  ratio), NUL-terminated base64 name.
- **Write** (framed V3, receiver `0x04`): see "Preset writes as OBSBOT Center
  sends them" below — captured from Center itself, per model. On the Tiny 2:
  ADD `0x3944` / UPDATE_ONLY `0x3E04` = `idx u32` + pan, tilt, roll, zoom f32
  + `-1000.0` sentinel; RECALL `0x39C4` = `idx u32` + four `1.0` f32; DELETE
  `0x3984` = `idx u32`.
- **Recall on Linux** leaves uvcvideo's cached pan/tilt stale; tinyctl also
  writes the slot's pan/tilt through UVC.
- **Power-on position**: `AI_SET_GIM_BOOT_POS` `0x3844` = six f32
  `[0, yaw, pitch, roll, zoom, 0]` (exactly 24 bytes — 20 is silently
  discarded); `AI_GET_GIM_BOOT_POS` `0x3884` (header-only GET) reads it back;
  `AI_RST_GIM_BOOT_POS` `0x38C4` restores the factory pose. lxman confirmed it
  by write → physical replug. It is one pose, not a link to a slot.
  **OBSBOT Center never sends `0x3844`**: its "As Initial State" uses `0x3EC4`
  with the same 24-byte layout on both models (below), and tinyctl now does too.
- **Per-preset "Additional settings"** (OBSBOT Center: AI mode, tracking,
  image…) are probably the **actions** records: `AI_GET_PRESETS_ACTIONS`
  `0x3DC4` / `AI_SET_PRESETS_ACTIONS` `0x3D84`, and for the power-on state
  `AI_GET_BOOT_PRESETS_ACTIONS` `0x3E84` / `AI_SET_BOOT_PRESETS_ACTIONS`
  `0x3E44`. The selector-13 preset entry holds only pose + name.
- **What went wrong here — revised.** tinyctl's "update" used `0x3E04`
  (`AI_SET_PRESET_UPDATE_ONLY`). After those writes the Tiny 2 had hue,
  contrast, saturation and sharpness at 0 in Desk mode and stopped confirming
  tracking; rebuilding the presets and initial state in OBSBOT Center fixed
  it. A USB capture of Center (2026-11-23) shows **Center itself updates Tiny 2
  presets with `0x3E04` in exactly tinyctl's layout**, so the layout was not
  the cause. What tinyctl did differently: it took the pose from the UVC
  controls (stale after the camera moves itself) with a guessed zoom scale,
  set the power-on pose with `0x3844` (Center uses `0x3EC4`), and deleted
  without clearing the slot's settings record (Center sends `0x3D84` after
  `0x3984`). All three now follow Center; writes stay disabled until each is
  replay-tested on hardware.
- **Actions record layout** (40 bytes, same for each preset via `0x3DC4`
  with a `u32` slot index in a `0x21` GET, and for power-on via `0x3E84`).
  Decoded on a Tiny 2 by setting distinct values in OBSBOT Center:

  | Byte | Field | Values seen |
  |---|---|---|
  | 0 | AI mode | `ff` none, `00` normal, `01` upper, `05` desk, `06` whiteboard, `09` group (`02`–`04` inferred: close-up, headless, lower). Hand is not offered for presets |
  | 1 | tracking speed | `00` standard, `01` motion |
  | 2 / 3 | auto focus on / focus target | `01` / `00` global, `01` face |
  | 6 / 7 | auto exposure on / exposure target | `01` / `00` global, `01` face |
  | 8 | exposure compensation | index, 9 = 0, +3 per EV step (12 = +1) |
  | 13 | white balance | `00` auto, `05` manual |
  | 14–15 | WB temperature u16 | e.g. `0x1130` = 4400 |
  | 17 / 19 | background blur on / level | `00`/`01`, level 1–8 |
  | 20–23 | contrast, saturation, sharpness, hue | 0–100 each |

  `ff` (or `80` at byte 8) = "not set"; Center writes these when a control is
  set to off. Bytes 4–5, 9–12, 16 and 18 are constant so far. The camera
  applies the **power-on** copy at boot (colour and tracking), but a preset
  **recall** (`0x39C4`) only moves — OBSBOT Center applies the rest itself,
  and so does `tinyctl preset recall`. The power-on record is a copy made by
  "As Initial State"; editing the preset afterwards does not change it. The
  first field of `AI_GET_GIM_BOOT_POS` is the 0-based slot it was copied from.
- **Boot actions record, first decode** (Tiny 2, 40 bytes via `0x3E84`). Unset:
  `fe ff ff ff ff ff ff ff 80 ff ff ff ff ff ff ff 00…`. After Center's "As
  Initial State" with Desk mode at tilt 30°:
  `05 ff 01 00 10 00 01 00 0c 32 00 40 00 00 b8 0b 00 00 00 00 ff ff ff ff 00…`.
  Byte 0 = `05` = Desk (the Tiny 2 AI category); bytes 14–15 = `0x0bb8` =
  3000 = tilt 30.00° in hundredths. The rest is not yet decoded.
- **Tiny 3 differs** (one preset saved, read-only dumps):
  - `AI_GET_GIM_BOOT_POS` returns **38 bytes**: `u32` slot index, one pad
    byte, then *unaligned* f32 yaw, pitch, roll, zoom, then four more f32
    (`0.5, 0.5, 1.0, 1.0` — possibly a framing rectangle) and a pad byte.
    Example: `00 00 00 00 | 00 | e2 7a fc c0 (−7.89) | 67 66 46 40 (3.10) |
    0 | 1.0 | 0.5 | 0.5 | 1.0 | 1.0 | 00`.
  - The 40-byte actions record has a different layout, e.g.
    `0b 05 01 01 00 00 01 01 09 4a 01 01 00 00 48 0d 00 00 00 00 ff ff ff ff
    00 ff 00 80 00 80 00 1c 1c ff…` (`0x0d48` = 3400 at 14–15, likely WB).
    The power-on copy equals preset 1's, so "As Initial State" copies here too.
  - Flat selector `0x0C` gives no usable list, and slots without a preset do
    not answer `0x3DC4`. The list, names and poses come from other commands
    (`0x3D04`, `0x3CC4`, `0x3A44` with a 5-byte request) — see "Preset writes
    as OBSBOT Center sends them".
- **Tiny 3 actions record, decode from three Center presets** (40 bytes via
  `0x3DC4`; the power-on copy equals the "As Initial State" preset's):

  | Byte(s) | Field | P1 | P2 | P3 | Notes |
  |---|---|---|---|---|---|
  | 0 | human tracking | `ff` | `ff` | `ff` | `0b` single, `0c` group, `ff` disabled (round 2) |
  | 1 | tracking speed | `06` | `05` | `07` | `05` slow, `06` medium, `07` fast (round 2: all slow = `05`) |
  | 2 / 3 | auto focus / AF mode | `01`/`01` | `01`/`00` | `00`/`01` | on/off; `01` face, `00` global |
  | 4–5 | manual focus u16 | 0 | 0 | 52 | slider ~50% |
  | 6 / 7 | auto exposure / AE mode | `01`/`01` | `01`/`00` | `00`/`01` | same as Tiny 2 |
  | 8 | AE compensation | `09` | `0c` | `09` | same as Tiny 2 (9 = 0, +3 per EV) |
  | 9 | shutter? | `32` | `32` | `1f` | P3 1/320 — likely an index |
  | 11 | ISO / 100 | `01` | `01` | `16` | P3 ISO 2200 |
  | 13 | WB mode | `00` | `00` | `05` | `05` manual |
  | 14–15 | WB temp u16 | 4000 | 4000 | 4000 | P3 4000K |
  | 16 | not an "image set" flag | `01` | `01` | `00` | a later preset had image values 46–49 with `00` here; read the values (`ff` = unset) |
  | 17 / 19 | blur on / level | `01`/`02` | `00`/`02` | `00`/`00` | |
  | 20–23 | contrast, sat, sharp, hue | 46 47 48 49 | 36 37 38 39 | `ff`×4 | |
  | 24 | auto zoom | `00` | `00` | `01` | `00` off, `01` full body (other framings not seen) |
  | 25 | AI mode | `02` | `00` | `02` | `00` desk, `01` whiteboard, `02` voice, `ff` disabled |
  | 27, 29 | constant | `8d`, `a2` | | | |
  | 31 / 32 | AWB shift B-A / G-M | `26`/`2b` | `18`/`10` | `1c`/`1c` | value = (byte − 28) / 4: 2.5/3.75, −1/−3, 0/0 |
  | 33 / 34 | ISO range lower / upper | `ff`/`ff` | `02`/`07` | `ff`/`ff` | index 1 = 100 … 8 = 12800 (P2 200–6400); `ff` = full range |

  Human tracking and AI mode exclude each other in OBSBOT Center: in round 1
  P1 and P3 asked for both, and voice won (byte 0 `ff`). Round 2 (single /
  group / whiteboard, slow, auto zoom off, everything else unset) separated
  bytes 0, 1, 24 and 25. Controls a preset leaves unset are stored as `ff`.
  `tinyctl preset recall` on the Tiny 3 applies human tracking (single →
  normal, group), desk, whiteboard, focus, exposure, WB and the image values;
  voice, tracking speed, auto zoom, ISO and WB shift have no USB command.
- **Tiny 3 boot pose** (38 bytes, P2 as initial state):
  `01 00 00 00 | 00 | −4.58 | −3.10 | 0 | 1.66 | 0.5 | 0.5 | 0.6024 | 1.0 | 00`
  — slot index, pad, unaligned f32 yaw, pitch, roll, zoom, then what looks
  like a crop window: centre 0.5/0.5 and width 0.6024 = 1/1.66.
- **Tiny 3 preset poses are readable** — the earlier probes used the wrong
  request length. `0x3A44` answers a **5-byte** request (u32 slot + one `0`
  byte) with the i16 record below; a 4-byte request gets a malformed reply.
  `0x3B44` / `0x3B04` do not answer on the Tiny 3; Center uses `0x3D04` /
  `0x3CC4` there.
- Replies: flags `0x09` is an ACK with no payload (stale bytes follow), `0x89`
  an error with the code at bytes 14–15; both are handled by `frame::parse`.

### Preset writes as OBSBOT Center sends them

Captured from OBSBOT Center 2 over USB (QEMU `usb-host` pcap of a Windows VM,
2026-11-23) on a Tiny 3 (`3564:ff02`) and a Tiny 2 (`3564:fef8`). Raw notes,
captures decoder and replay tool: branch `tiny3-preset-research`,
`research/tiny3-presets/`. All framed V3, receiver `0x04`, slots 0-based on
the wire.

**Pose records** (24 bytes). Center takes the live pose from `GIM_STATE`
`0x6604` (pan = i16 at 10, tilt = i16 at 8, deci-degrees in the gimbal's own
sign; converted as `i16 as f32 * 0.1`) and zoom from `0x6804` (f32).

- Tiny 2: `u32 slot | f32 pan | f32 tilt | f32 roll 0 | f32 zoom | f32 trailer`
  — trailer `-1000.0` in ADD / UPDATE_ONLY, `0` in stored and power-on records.
- Tiny 3: `u32 slot | i16 pan×100 | i16 tilt×100 | i16 roll 0 | u16 zoom×100 |
  i16 x0, y0, x1, y1 | u32 0`. The box is recomputed by the camera (it always
  reads back centred on 50, width ≈ 100/zoom); Center writes `50 ± 25000 //
  zoom100` in ADD and `(0, 0, w, w)`, `w = round(10000 / zoom100)`, in the
  power-on write.

| Action | Tiny 2 | Tiny 3 |
|---|---|---|
| List slots | `0x3B44` → u8 per slot | `0x3D04` → u8 per slot, **in save order** |
| Read name | `0x3B04` + u32 slot | `0x3CC4` + u32 slot |
| Read pose | `0x3A44` + u32 slot (4 B) | `0x3A44` + u32 slot + `00` (5 B) |
| Save new | not captured (`0x3944` assumed) | `0x3944` ADD, then `0x3A84` name (default `PresetN`) |
| Overwrite | `0x3E04` UPDATE_ONLY | `0x3944` ADD again, then `0x3A84` |
| Rename | `0x3A84` u32 slot + ASCII | same |
| Recall | `0x39C4` u32 slot + 4 × f32 1.0 | same |
| Settings | `0x3D84` u32 slot + 40 B, then `0x3E04` with the **live** pose | `0x3D84`, `0x1D44` × 2 (OPA), `0x3E04` (i16 record) |
| As Initial State | `0x3EC4` with the `0x3A44` record, then `0x3E44` settings | `0x3EC4` (i16), `0x3E44`, `0x1C84` × 2 (OPA copy) |
| Delete | `0x3984` u32 slot, then `0x3D84` with an unset record | `0x3984` (preset had no settings) |

OPA records (Tiny 3; contents not decoded): read `0x1D04` + u32 slot + u32 sub
(0, 1) → 39 bytes; power-on read `0x1C44` + u32 sub; power-on write `0x1C84` =
u8 sub + the 39 bytes; preset write `0x1D44` = u32 slot + u8 sub + 39 bytes.

Replayed from Linux on the Tiny 3 with Center's exact bytes: save (ADD +
name), recall and delete — read back exactly, no change to the status block,
power-on records or image controls. Not yet replayed: settings and power-on
writes (either model), and any Tiny 2 write.

Side observations: the Tiny 3 comes back from every re-enumeration with
manual white balance (tiny-guard restores auto); it reports tracking as off
while nobody is in view; Center applies preset settings live while its editor
is open, and Center's settings save stores the live pose, so a preset moves if
tracking moved the camera meanwhile.

Identification with several cameras:

- These cameras publish **no USB iSerial**, so `/dev/v4l/by-id` names carry no
  serial and two identical models collide (`…OBSBOT_Tiny_2-video-index0`).
  `by-path` names are unique but tied to the port.
- Discovery therefore walks sysfs (`/sys/class/video4linux/*/index == 0` whose
  USB ancestor has `idVendor == 3564`), and the stable id is the 14-character
  vendor serial from `UG_GET_SN` (below), which can be read without waking a
  sleeping camera. It is cached per USB port + devnum, so each camera is opened
  for it at most once per plug-in.

## USB interface topology

Parsed from cached sysfs descriptors (`/sys/bus/usb/devices/<port>/descriptors`),
which does **not** open or wake the device:

| Interface | Class | Driver | Role |
|---|---|---|---|
| 0 | `0e/01` video control | `uvcvideo` | UVC control (camera terminal, processing unit, **extension unit**) |
| 1 | `0e/02` video streaming | `uvcvideo` | Video (bulk EP 0x81) |
| 2 | `01/01` audio control | `snd-usb-audio` | Mic control |
| 3 | `01/02` audio streaming | `snd-usb-audio` | Mic (iso EP 0x82) |
| 4 | `02/02/01` CDC ACM control | `cdc_acm` | → `/dev/ttyACM0` (int EP 0x83) |
| 5 | `0a/00` CDC data | `cdc_acm` | Data half of the ACM port (bulk EP 0x85 in / 0x04 out) |

Interfaces 4+5 form **one** serial port. CDC descriptors: header `1001`
(CDC 1.10), call mgmt `0005`, ACM capabilities `02` (line coding only),
union `0405`. This ACM channel is the suspected proprietary transport used
by OBSBOT Center.

## UVC extension unit (interface 0)

```
bUnitID          = 2
guidExtensionCode= 9a1e7291-6843-4683-6d92-39bc7906ee49   (little-endian UUID form)
bNumControls     = 19
bmControls       = ff ff 3f 00   → control bits 0..21 set (selectors 1..22 candidates)
```

Read-only probe results (GET_LEN / GET_INFO / GET_CUR via `UVCIOC_CTRL_QUERY`,
2026-08-31, fw 0510): **selectors 1–22 all exist, all report length 60 bytes,
all report caps 0x03 (GET+SET)**; selectors ≥23 return ENOENT.

This XU is the **same one the OBSBOT Tiny 2 uses** (bUnitID 2, GUID
`9A1E7291-6843-4683-6D92-39BC7906EE49`, 19 controls). The GUID is not exposed
by cached sysfs on this unit but the vendor protocol below is confirmed
byte-compatible, so the Tiny 3 Lite speaks the Tiny 2 wire protocol. Two
selectors carry everything:

| Selector | Role | Confirmed on Tiny 3 Lite |
|---|---|---|
| `0x02` | Framed **V3** command channel + reply mailbox | ✅ yes |
| `0x06` | 60-byte status block; also raw-TLV write target (AI/HDR/exposure/FOV) | ✅ yes |

## The framed V3 protocol (selector 0x02) — CONFIRMED on Tiny 3 Lite

60-byte frame, zero-padded, little-endian throughout:

```
off 0    : 0xAA                     magic
off 1    : FLAGS   0x25 = SET (with nested payload) · 0x01 = header-only GET
off 2-3  : seq     u16   (reply echoes it back — match on this)
off 4-5  : len     u16 = 0x000C     (bytes 0..11 are covered by the header token)
off 6-7  : token   u16   CRC-16/USB over bytes[0:6]+00 00+bytes[8:12]
off 8    : sender  = 0x0A            (host)
off 9    : receiver                  (subsystem id: 0x02 camera, 0x03 gimbal, 0x04 AI, 0x0D upgrade)
off 10-11: cmd     u16   wire command id
--- nested payload segment, present only when there is a payload ---
off 12-13: len2    u16   payload length
off 14-15: token2  u16   CRC-16/USB over bytes[12:14]+00 00+payload
off 16.. : payload
```

**CRC-16/USB**: poly `0xA001` (reflected 0x8005), init `0xFFFF`, refin=refout=true,
xorout `0xFFFF`. Validated against nine Tiny4Linux known-good frames AND live
against this device.

**Flags byte is the key to readback.** SETs use `0x25`; **GETs must use `0x01`**
or the device returns zeros. This was verified live: `UG_GET_SN` framed with
`0x01` returned the real 14-char serial; the reply came back with flags `0x29`,
sender/receiver swapped.

**Reply mailbox rules** (all confirmed live): `SET_CUR` the request frame to
selector `0x02`, then `GET_CUR` selector `0x02` and parse. The mailbox retains
the previous reply, so **validate that reply seq AND cmd match the request**;
poll ~6–12× at 50 ms because reply latency exceeds a fixed sleep. GETs are
answered; **SET commands (sleep/wake/recenter) are fire-and-forget and return
no mailbox reply** — verify their effect by the status block or by behaviour,
never by a reply.

### Confirmed commands (live on this Tiny 3 Lite unit)

| Feature | flags | cmd | receiver | payload | Result |
|---|---|---|---|---|---|
| Get serial number | `0x01` | `0x18C8` | `0x0D` | — | ✅ `RMOWUHI3111PLN` (14 ASCII) |
| Get UUID | `0x01` | `0x1808` | `0x0D` | — | ✅ 24 bytes |
| Sleep | `0x25` | `0xA0C2` | `0x02` | `01 00 00 00` | ✅ **LED off + gimbal parks** (physically verified) |
| Wake | `0x25` | `0xA0C2` | `0x02` | `00 00 00 00` | ✅ **LED on + gimbal lifts** (physically verified) |
| Gimbal recenter | `0x25` | `0x00C3` | `0x03` | `00 00 00 00 00 00` | ✅ centered (frame-verified) |

Byte order note: `cmd` bytes on the wire are little-endian, e.g. sleep = `C2 A0`.

### Experimental commands (implemented, NOT verified on this unit)

Carried from the Tiny 2 protocol and implemented in the code, but not exercised
against this camera — treat as unverified:

| Feature | flags | cmd | receiver | payload |
|---|---|---|---|---|
| Gimbal move-to-angle | `0x25` | `0x6444` | `0x04` | roll, pitch, yaw — 3× float32 LE (motor degrees) |
| Tracking speed | `0x25` | `0x0CC4` | `0x04` | `00` standard / `02` sport |

Absolute pan/tilt via the standard UVC controls (`tinyctl pan`/`tilt`) is the
verified path for positioning; `gimbal_move` is kept only as a documented
alternative.

### Raw-TLV commands (selector 0x06) — CONFIRMED

Distinct from framed V3: write a raw `[tag][len][value…]` zero-padded to 60
bytes directly to selector `0x06` (no magic, no CRC). Effect shows in the
status block.

Payload is always `[tag, 0x02_or_0x01, ...]` zero-padded to 60.

| Tag | Control | Value | Result |
|---|---|---|---|
| `0x0b` | Firmware auto-sleep timer | `[0x02, seconds_lo, seconds_hi]`; zero disables; readback at status `0x0a/0x0b` | ✅ Tiny 3 Lite 120→0 verified |
| `0x16` | AI tracking | `[0x02, category, submode]` (see below) | ✅ verified; status byte `0x18`=category, `0x1c`=submode |
| `0x01` | HDR / WDR | `[0x01, on]` | ✅ toggles (status byte `0x06`) |
| `0x03` | face-priority AE | `[0x01, mode]` — 0 global / 1 face (needs auto-exposure on) | ⚠️ command accepted; not visually verified |
| `0x04` | field of view | `[0x01, level]` — 0 wide 86° · 1 med 78° · 2 narrow 65° | ✅ **frame-verified** (narrow is a visibly tighter crop than wide) |

**AI tracking mode encoding** — `16 02 <category> <submode>`, reconciled from
Tiny4Linux + lxman and confirmed live. The category byte is what status byte
`0x18` reports back:

| Mode | category | submode | bytes |
|---|---|---|---|
| Off | 0 | 0 | `16 02 00 00` |
| Human, normal | 2 | 0 | `16 02 02 00` |
| Human, upper body | 2 | 1 | `16 02 02 01` |
| Human, close-up | 2 | 2 | `16 02 02 02` |
| Human, headless | 2 | 3 | `16 02 02 03` |
| Human, lower body | 2 | 4 | `16 02 02 04` |
| Group | 1 | 0 | `16 02 01 00` |
| Hand | 3 | 0 | `16 02 03 00` |
| Whiteboard | 4 | 0 | `16 02 04 00` |
| Desk | 5 | 0 | `16 02 05 00` |

## Standard UVC controls — two gotchas for Linux implementers

**GETs do NOT wake the camera; streaming does.** A framed V3 GET, an XU status
GET, and `VIDIOC_G_CTRL` reads all work on a *sleeping* camera and leave it
asleep (verified: read `sleep=1`, then `wake` cleared it — the read didn't wake
it). What wakes the camera is starting a *stream* (`VIDIOC_STREAMON`, i.e. any
capture — ffmpeg, a browser, `v4l2-ctl --stream-mmap`). So a status/identity
tool is safe to run against a sleeping camera; only capture wakes it.

**Pan/tilt readback is cached by uvcvideo.** `VIDIOC_G_CTRL` on
`pan_absolute`/`tilt_absolute` returns the last value the *driver* wrote, not a
live hardware read (uvcvideo caches controls lacking the AUTO_UPDATE quirk). So
after a vendor recenter frame (`0x00C3`), the gimbal physically centers but the
UVC readback still reports the old angle. `tinyctl` implements recenter as UVC
`pan=0`/`tilt=0` instead, which both moves the gimbal and keeps readback honest.

**ioctl-number gotcha (cost real time here):** `VIDIOC_G_CTRL`/`S_CTRL` are
`_IOWR('V', 27, …)` / `_IOWR('V', 28, …)` — 27 and 28 are **decimal** (`0x1B`,
`0x1C`). Written as if hex (`0x27`/`0x28`) the ioctl silently targets the wrong
number and every control read/write fails. Correct values on x86_64:
`VIDIOC_G_CTRL = 0xC008561B`, `VIDIOC_S_CTRL = 0xC008561C`,
`UVCIOC_CTRL_QUERY = 0xC0107521`.

### Status block (selector 0x06 GET_CUR) decode

Live blob observed: `2e0100020000000100 01 78 0000 01 01 …`. Decoded offsets
(offsets from Tiny4Linux status.rs):

| Offset | Field | Status |
|---|---|---|
| `0x0a/0x0b` | auto-sleep seconds, u16 LE; 0 disables | ✅ 120→0 and 600→0 verified; camera remained awake |
| `0x02` | sleep (0=awake, 1=sleep) | ✅ reacts (`00` awake / `01` asleep) |
| `0x06` | HDR (bool) | ✅ reacts to the HDR TLV |
| `0x18` | AI mode enable | ✅ `00` idle → `02` when human-tracking on |
| `0x1c` | AI framing | ✅ tracks the submode |
| `0x07` | face-priority AE (0 global, 1 face) | ✅ Tiny 2 + Tiny 3 (`tinyctl probe face-ae`) |
| `0x11` | field of view (0 wide, 1 medium, 2 narrow) | ✅ Tiny 2 + Tiny 3 (`tinyctl probe fov`). Byte `0x04` also moves with FOV (`00/06/0f` Tiny 3, `00/05/0f` Tiny 2) — likely the crop amount |
| `0x21` | tracking speed (0=std, 2=sport) — Tiny 2 lineage notes | ⚠️ **wrong on Tiny 2** (it reports at `0x24`); unexercised on Tiny 3 Lite |
| `0x24` | tracking speed on the **Tiny 2** (0=std, 2=sport) | ✅ Tiny 2 (`tinyctl probe track-speed`). The Tiny 3 accepts the speed frame but no status byte follows it and no visible change was seen, so it is treated as unsupported there |

**Reading the status block does not wake the camera.** It is a control GET, not
a stream, so it can be read on a *sleeping* camera and leaves it asleep
(verified: read `sleep=1` four times over ~6 s and it stayed asleep; only the
vendor `wake` command cleared it). So the status block **is** a usable sleep
indicator — this supersedes an earlier note here that claimed reading it might
wake the camera.

## Standard UVC controls (verified via `v4l2-ctl --list-ctrls-menus`)

User controls:

| Control | Range | Default | Notes |
|---|---|---|---|
| `brightness` | 0–100 | 50 | |
| `contrast` | 0–100 | 50 | |
| `saturation` | 0–100 | 50 | |
| `hue` | 0–100 | 50 | |
| `white_balance_automatic` | bool | 1 | see WB quirk below |
| `red_balance` / `blue_balance` | 0–255 | 127 | **danger — see WB quirk** |
| `gain` | 1–64 | 1 | |
| `power_line_frequency` | menu 0–2 | 3(!) | 0=off 1=50Hz 2=60Hz |
| `white_balance_temperature` | 2000–10000 step 100 | 5000 | |
| `sharpness` | 0–100 | 50 | |
| `backlight_compensation` | 0–18 | 9 | |

Camera controls:

| Control | Range | Default | Notes |
|---|---|---|---|
| `auto_exposure` | menu 0/1/3 | 0 | 0=Auto 1=Manual 3=Aperture Priority |
| `exposure_time_absolute` | 1–2500 | 330 | inactive while auto |
| `pan_absolute` | ±468000 step 3600 | 0 | ±130° in 1/3600° units |
| `tilt_absolute` | ±324000 step 3600 | 0 | ±90° |
| `focus_absolute` | 0–100 | 0 | inactive while auto-focus on |
| `focus_automatic_continuous` | bool | 1 | |
| `zoom_absolute` | 0–100 | 0 | |
| `zoom_continuous` | -100–100 | 100 | readback can return out-of-range garbage (245 observed) |
| `pan_speed` | -80–80 | 10 | |
| `tilt_speed` | -120–120 | 20 | |

## Firmware quirks (all verified the hard way)

### 1. Last-written-control-wins white balance

The firmware treats whichever WB control was written **most recently** as the
active WB source. To set a manual color temperature:

```
white_balance_automatic=0   # first
(brief pause)
white_balance_temperature=N # LAST — write nothing after it
```

Writing `red_balance`/`blue_balance` *after* temperature makes those values
literal channel gains (127/127 → half red, half blue, double green → saturated
neon-green image). **Control readbacks look correct while the image is
broken** — never trust readback alone; verify with a captured frame.
`white_balance_automatic=1` is always a safe, watchable fallback.

### 2. Streaming wakes the camera; plain control reads do not

**Refined by testing.** *Starting a capture stream* wakes the camera (LED on,
gimbal live) — ffmpeg, a browser, any `VIDIOC_STREAMON`. But merely opening the
node for **control** ioctls (`VIDIOC_G_CTRL`, XU GET/SET, framed vendor GETs)
does **not** wake a sleeping camera — those reads work while it sleeps and leave
it asleep. So `tinyctl status`/`info` are safe on a sleeping camera; only capture
wakes it. Idle *monitoring* still must hold **no** fd so USB autosuspend can
engage — inotify on the node works (it doesn't open the device).

The earlier tests observed runtime autosuspend after all interfaces became
idle; they did **not** establish that vendor sleep cannot occur during calls.
Later live testing reproduced vendor sleep while ALSA capture remained RUNNING.
The guard therefore checks vendor power state during both microphone and video
use, holds a control descriptor while awake is required, and sends a verified
wake when needed. Explicit user sleep overrides this protection. A control
write completing is not sufficient evidence of a completed gimbal/power
transition; sleep/wake now poll readback for up to three seconds.

**2026-09-28 correction:** repeated natural sleep/wake was observed every
124–126 seconds while the guard held a control descriptor and ALSA capture was
RUNNING. Selector-6 status bytes 10..12 contained `78 00` (120 seconds).
Sending raw TLV `0b 02 00 00` changed those bytes to `00 00`; the sleep bit
remained zero. This is the firmware auto-sleep timer, not USB autosuspend.
The guard must disable this timer **before** it expires, not merely recover
from sleep after the timer has already parked the camera. Timer command layout
is independently documented by [meet4k](https://github.com/samliddicott/meet4k)
and the [OBSBOT SDK call audit](https://github.com/vampyren/obsbot4linux/blob/main/docs/dev/SDK_REDROP_2026-05.md)
(`cameraSetSuspendTimeU`, TLV header `0x020b`). Tiny 3 Lite live readback was
confirmed here; other models remain unverified for this field.

Validation: a seven-minute observation (1,638 status samples) after disabling
the timer saw zero sleep samples and zero nonzero-timer samples. After installing
the updated guard, injecting `0b 02 58 02` verified the full 600-second readback;
the guard cleared it to zero within the test's five-second deadline without a
sleep transition. Journal history showed no reactive wake events after the
120-second timer was disabled.


### 3. Chromium resets WB on every stream open

Chromium-based apps (Chrome, Slack, Electron) write `white_balance_automatic=1`
each time they open a stream. Any WB persistence design must survive that.

### 4. `v4l2-ctl --wait-for-event` can hang forever

If the device re-enumerates, the waiting fd is dead and the call never
returns. Always wrap in `timeout(1)`.

### 5. Auto WB drowns in green rooms

Known Tiny-series weakness: in a green-painted room, auto WB overcorrects and
the image goes magenta/unusable. Manual temperature ≈4000 K is a good baseline
in such a room. Keep target temperature configurable.

## Probe log

| Date | Probe | Result |
|---|---|---|
| 2026-08-31 | Parse sysfs descriptors (no device open) | Found XU bUnitID=2 GUID `9a1e7291-6843-4683-6d92-39bc7906ee49`, 22 selector candidates; CDC ACM pair at if 4+5 |
| 2026-08-31 | MJPG 1080p capture while idle | Wakes device (`runtime_status` → `active`), re-suspends ~2 s after close |
| 2026-08-31 | XU GET_LEN/GET_INFO/GET_CUR sweep, selectors 1–32 | 1–22 exist, uniform 60-byte length, all GET+SET; ≥23 ENOENT; non-zero payloads on 3,4,6,7,9,10,14 |
| 2026-08-31 | Framed V3 `UG_GET_SN` (flags 0x01) | ✅ reply flags 0x29, serial `RMOWUHI3111PLN` — confirms Tiny 2 V3 protocol + CRC-16/USB work on Tiny 3 Lite |
| 2026-08-31 | AI tracking on `16 02 02 00` → selector 6 | ✅ status byte 0x18 → 02; captured frame showed gimbal re-framing on subject |
| 2026-08-31 | AI tracking off `16 02 00 00` | ✅ status byte 0x18 → 00 |
| 2026-08-31 | Gimbal recenter cmd 0xC300 receiver 0x03 | ✅ frame-verified return to centered view |
| 2026-08-31 | Sleep cmd 0xA0C2 payload 01000000 | ✅ **verified**: LED off, gimbal parked (physical observation) |
| 2026-08-31 | Wake cmd 0xA0C2 payload 00000000 | ✅ **verified**: LED on, gimbal lifted back up (physical observation) |
| 2026-08-31 | Status GET on a sleeping camera | ✅ read `sleep=1` without waking it; only `wake` cleared it — GETs don't wake |
| 2026-08-31 | UVC pan 20°/tilt 10°/zoom 60 | ✅ frame-verified gimbal moved; readback matched |
| 2026-08-31 | recenter via UVC pan=0/tilt=0 | ✅ frame-verified centered; readback honest (vendor 0x00C3 desyncs the cache) |
| 2026-08-31 | WB manual 4000K pin (auto=0, pause, temp last) | ✅ clean image, red/blue stayed 127, no neon-green |
| 2026-08-31 | AI track normal/upper, HDR on/off via tinyctl | ✅ status round-trip confirms each |
| 2026-08-31 | tiny-guard integration | ✅ zero-fd idle (camera suspends), re-pins WB within ~4s of an app flipping it to auto |
| 2026-08-31 | FOV wide vs narrow TLV `04 01 00`/`04 01 02` | ✅ frame-verified: narrow is a visibly tighter crop than wide |
| 2026-08-31 | Status GET ×4 on a sleeping camera | ✅ stayed `sleep=1` across ~6 s; control reads don't wake it |
