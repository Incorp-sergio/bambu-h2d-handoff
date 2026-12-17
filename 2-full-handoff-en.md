# HANDOFF — Bambu H2D print line (ornaments + TACOMA letter)

Rewritten 15.12.2026. The blow-by-blow of the 14–15.12 repair is in git: `git show c78ff6761:handoffs/HANDOFF-BAMBU-PRINT.md`.
the owner's 3D printing on the office Bambu Lab H2D. Claude does everything with local scripts; never touch his PC
mouse/screen, never ask him to click in a slicer, no third-party MCP. He wants clear pictures and one step per message.

## Start here (any account, any chat)
- Online: full version = this file in the private GitHub repo of this project; readable page with pictures and without access data = link at the end of §4.
- Printer commands work only from the Mac that has this repo (it reaches the laser PC over SSH). Another account on that Mac can continue at once; from anywhere else
  you can read and plan, not print.
- How he wants to work: Russian, short, plain text. **No buttons or question boxes.** One step per message. Pictures on his own photos. Least work for him first.
  For looks: several numbered variants in one picture. Answer the question he asked; say plainly what is not checked.
- Decided, do not reopen: black ABS + red PETG; chamber 50; black keyed into red; ballerina no. 2; letter printed first.

## §0 State (15.12.2026): PARKED UNTIL THURSDAY 17.12

- Goal: 3 ornaments (ballet, Georgia, BEST WIFE, 3 inch) + TACOMA 16-23 letter T at real size, black + red, clean in both
  colours. **Nothing has been printed to the end yet.**
- **Red (PETG, left nozzle):** loads, flows, first layer of all objects was perfect. Its UNLOAD was never tested after the repair.
- **Black (ABS, right nozzle):** blocked. A cut remnant sits in the right extruder: no flow, cannot be pulled back, sensor stays on.
  At 280 C, reverse/forward and the AMS pushing from behind did not move it. Do not repeat that: it only grinds the filament.
- Printer: heaters off, bed clean, door closed, no error. Do not heat or move it before he (or someone) is there.
- He is in the office only on Thursday 17.12.

### Thursday, in this order
1. `cam.py`: empty bed, no hands. Head to the door (`tofront.py`).
2. **Least work first, stop at the first success** (the owner 15.12: «минимум для починки», he rejected the full strip-down). One step per message,
   pictures on HIS OWN photos (wiki pictures rejected: «не похожи на мой принтер»).
   a. No disassembly, `unjam/m1-min.jpg`: right tube out, push the white arm to the RIGHT (off the gear) and hold, pull the thread UP with pliers. An owner fixed the right
      side exactly so (forum 253524). Tell him, then heat the right nozzle to 270 remotely so a thread that reaches into the hotend lets go; hands stay on top.
   b. Only if it does not come: heat off, cool down, power off, ONLY the right hotend off (`m2-right-hotend`), pull the thread down from below.
   c. Last resort: left hotend and the plate too (`h3-screws`, `h4-pull`). Cutter notch up, spring in the LEFT slot, do NOT hold the side handle.
   After any of them: a phone light into the right channel (`h5-light`), then the right `info` bit 0x2 must be OFF before loading black. Still on with an
   empty channel = a sliver in the filament sensor (forum 163717).
   Why there (inference, not seen yet): motor turns but the thread moves neither way, the hot nozzle gives nothing, the sensor never clears, and an owner
   found the right thread is cut ~10 mm above the hotend and stays in the guide (left 2–3 mm).
   Sources: forum.bambulab.com/t/ 163717 (sensor sliver), 253524 (arm off the gear, fixed), 232356 (right hotend, guide).
3. He can leave. Remotely, for EACH colour: load → flow SEEN on camera against a light background → unload → load again.
   All four must pass for both colours. One failed or skipped = no start.
4. **First print = `letlock` (letter alone, ~39 min, 4 real colour changes), not the 6 h plate.** It proves both colours and the changes cheaply.
   Red runs alone up to 6.2 mm, so the first black change comes late: stay until all 4 changes have passed.
5. Letter good → the ornaments, `ornlock` (~3 h 12 min), or everything on one plate, `alllock` (~3 h 26 min).

### Material: stay with black ABS (15.12)
- the owner questioned the PETG swap («зачем? у нас же вроде не возникло никакой проблемы»). The black jam is a cut remnant, not the material.
  Print the letter with ABS, chamber 50 C, then check by hand whether black holds on red. Raise black PETG again only if it peels or warps.

## §1 Traps (each one cost us time)

| Trap | What to do |
|---|---|
| "Loaded without error" was taken for "works". Black never flowed; the print stopped at the first change and he scraped the bed | Load, visible flow AND unload, both colours, before any start. A thin wisp is not flow |
| A cut stub keeps the extruder sensor on, so the AMS does not feed | Run the load until sensor bit 0x2 drops, then load again |
| Chamber 65 C (ABS profile) with PETG in the other nozzle: PETG softened and jammed | Keep the chamber low whenever PETG is on the plate (now 50 C, his word 15.12; Bambu's limit for this group is 45). The CLI does not warn |
| Long hot pushing of a jammed filament (70 mm at 250 C) probably welded it in | Two short pushes at most, then open it up |
| Flattened H2D preset had no start/change gcode, so the left nozzle got no offset: spaghetti | Merge the `... template <key>.json` files; `slice/m.json` already has them |
| Motion or heat with tools/hands inside | `cam.py` first, every time |
| Idle nozzle heat times out after 4–5 min, so later pushes are cold and prove nothing | Re-send `M104` before each push and check the actual temperature |
| In a failed-filament PAUSE no gcode runs and `abort` does nothing | `ams_control resume` = Retry once, else stop the print |
| A failed unload in idle (`ams_status` != 0) locks the motors and queues gcode | `ams_control abort` first |
| `print_error 0x300400c` looked like a fault | It only means "print cancelled" |
| Left side handle jammed because I told him to hold it pressed while fitting the plate | Cure was: two screws 2 turns loose, pull the handle top left |
| Step-by-step guessing with small dark pictures | Read the whole Bambu page first, then one big bright picture per step |
| "Red pops off when you flex the sheet" | False for one thin PETG layer, it must be scraped. Do not make him do it twice |
| No camera frame: helpers kept the OLD `cam.jpg`, so a stale photo could pass as proof | Fixed 15.12: `cam.py` exits 3, helpers print NO FRAME. Seen NO FRAME = no proof, no motion |
| `bambu.py` exit 3 after a command = sent, NOT confirmed | Check the printer before repeating, or the command runs twice |
| I proposed the full strip-down when one tube might be enough | Offer the least work first, strip down only if it fails |
| Wiki pictures of another printer confused him | Draw on his own photos |
| I drew a person by hand, twice rejected | Start from a real CC0 reference, show several variants |
| Working files lived only in a scratch folder | They are in the repo now (§4) |

## §2 Speed: measured by re-slicing our own models

Slicer estimates on Mac Bambu Studio (address: private repo), same models. **None of these variants has been printed yet.**

| Variant | Time | Nozzle changes |
|---|---|---|
| Old plate (`base`, = ornaments-fine3) | 6 h 13 min | 89 |
| Ornaments only, 0.08 | 4 h 50 min | 3 |
| Ornaments only, 0.08, faster hidden infill | 4 h 25 min | 3 |
| Ornaments only, 0.12 everywhere | 3 h 25 min | 3 |
| **`ornmix`: ornaments, 0.2 up to 4.6 mm then 0.08, faster hidden infill** | **3 h 26 min** | 3 |
| `ornmixiron`: the same + ironing of top faces | 4 h 07 min | 3 |
| Letter alone, as designed | 1 h 53 min | 88 |
| **`letmix`: letter, black only in the top 0.8 mm, 0.2 up to 6 mm then 0.08** | **50 min** | 11 |
| **`allmix`: everything on one plate with all of the above** | **3 h 54 min** | 13 |
| **USE: `letlock`, letter with the lock, hollow, shared lock layers** | **39 min** | 6 |
| **USE: `ornlock`, ornaments with the lock and the new ballerina, hollow, shared lock layers, snowflakes** | **3 h 12 min** | 7 |
| **USE: `alllock`, everything on one plate, hollow, shared lock layers, snowflakes** | **3 h 26 min** | 7 |

Counts are T commands, including the starting selection. Why it works:
- **The letter caused the changes.** Ornaments are red up to 6.2 mm and black above: one real change. The letter's black core ran through its
  whole height, so every layer on the plate needed both nozzles.
- Black is seen only from above, so 0.8 mm (10 layers) is enough. The letter's back becomes fully red instead of red/black.
- Fine layers matter only on the chamfer and the relief. The straight side below is hidden volume in thick layers; the join lies at the
  start of the ornaments' chamfer, where an edge is anyway. On `allmix` the letter also changes layer height at 4.6 mm, on its straight
  side: a faint line is possible there. `letmix` switches at its own chamfer.
- Design rule for new two-colour parts: put each colour at its own height; count changes before slicing; a colour that must share layers goes
  on its own plate.
- Outside evidence: CNC Kitchen measured a two-colour panda at 2 h on two nozzles versus 5 h through one AMS nozzle, 40 g versus 129 g.

### Hollow inside (the owner 17.12: as hollow as possible, only supports and the fastening) — in the `*lock` slices
- Infill 8 % gyroid (was 15 %), 3 bottom layers = 0.6 mm (was 7). Before: letter 51 min, ornaments 4 h 03, plate 4 h 29; with hollow alone 48 min / 3 h 35 / 3 h 58.
- Walls, top, relief and lock are unchanged. `top_shell_thickness` stays 1.0: lower it and the slicer makes the black insert sparse.
- Tried and not used: 5 % (letter 47 min, ornaments 3 h 26; top may sag over wider gaps), lightning 10 % (slower: 48 min 29 s / 3 h 41).
- The letter gains little: its time is the prime tower, colour changes and outer walls. Not printed yet: look for dimples on the red top;
  if there are any, return to 15 % infill.

### Fewer nozzle changes: 23 → 7 (the owner 17.12) — in the `*lock` slices
- The locks lay at different heights (ornaments 5.4–6.2 mm, letter 6.2–7.0) and each 0.08 layer there cost a change. Now `BASE` = 7.0 in
  `ornaments_build.py` (ornaments 9.0 mm thick, were 8.2; the letter stays 7.0) and 6.2–7.0 is printed in 0.2 layers (`KEY` in `slice_variants.py`).
  Plate 3 h 58 → 3 h 15. Of the 7 T commands, 2 are the start, 5 are real changes. Foot and red lip are two 0.2 layers each.
- Price: coarser steps on the top 0.8 mm of every red chamfer; the raised black relief keeps 0.08. Not printed yet: judge it on the letter first.
- Rebuild: `ornaments_build.py <out> 10 170` (170 = H2D plate centre, the default 128 is wrong here), then copy `plate-lock.3mf` to `slice/`.

### Christmas lettering and snowflakes (the owner 17.12, chosen from a preview) — in the `*lock` slices
- Ballet: «Merry Christmas» in script (SignPainter) along the bottom; Georgia: capitals (Arial Rounded Bold) along the top; heart: snowflakes only,
  BEST WIFE raised to the notch and the lines brought closer. Snowflakes replace all dots and stars. The approved dancer is untouched.
- Code: `arc_text` and `flake` in `ornaments_build.py`. Lines are ~0.8–0.9 mm; the script has a few thinner tips: check them on the print.
- Relief layers (the owner 17.12: ok if the detail does not suffer): 0.2 up to 8.6 mm, only the top 0.4 mm in 0.08 = 13 layers instead of 25.
  The sides are straight, so the outline stays (compared in the gcode: ~1 mm² of 3600 differs). Plate 4 h 04 → 3 h 26.
- Not used: a lower relief, 1.2 mm instead of 2.0, saves ~15 min more.
- Georgia: mountains are a free drawing, not a real ridge; now symmetric (one slope for all). The snow lines end exactly on the slopes; before, the middle peak showed a second contour.

### Lock: black keyed into red (the owner 15.12: one material must go into the other) — USE THE `*lock` SLICES
- The black relief used to lie flat on red and only the weak ABS/PETG bond held it. Now it goes 0.8 mm into the red (6.2–7.0 mm): a 0.4 mm neck at
  the FULL width of the line and a 0.4 mm foot 0.45 mm wider per side, so a red lip covers the foot. The visible outline does not change.
- Trap 17.12: the first lock had a neck 0.25 mm narrower per side. Under thin lines it nearly vanished: measured in the gcode it was 17 % of a
  snowflake's area, they would have snapped off. Now at least 92 % under each of the 50 black parts. Code: `lock_root`.
- Letter: the black insert is 0.45 mm wider per side in its lower half, under the red edge.
- Times and changes: table in §2 (`*lock` rows). Not printed yet, the holding force is not measured.
- Ballerina (15.12): he rejected the stick figure («квадратный робот») and my own redraw (arms not anatomical) and asked for a real dancer's contour.
  Now a real arabesque outline, CC0, https://svgsilh.com/image/2024547.html, in `slice/ballerina-arabesque.json`; hands redrawn as one soft line
  because a 0.4 nozzle cannot print the fingers. People and figures: start from a real reference, never draw by hand. **Approved 15.12 from six variants: «номер 2 ок». Do not change it.** Geometry lives in
  `ornaments_build.py` (it writes `plate-lock.3mf`; copy it to `slice/`). The older `*mix` slices still hold the OLD ballerina and no lock.

## §3 Banding and visible lines

Order of work, most useful first. Items marked (user) are forum anecdotes, not proof.
1. **Fallback if black peels or warps: one material, PETG + PETG.** Bambu's guide puts PETG in the low-temperature group, which softens in a chamber above
   45 C, and ABS in the high-temperature group. So the pair is a compromise by design: the chamber stays too cool for ABS. The bond
   is expected to be weak (not measured), which is why black is now locked mechanically (§2 Lock).
2. **Fewer nozzle changes.** Bambu lists toolhead/colour changes, sudden cross-section changes and flow changes as causes of layer marks. 89 → 13.
3. **Even outer-wall speed.** Keep 60 mm/s (Bambu support gave this same value for H2D banding; our preset already has it). Do not let single
   layers slow down: different layer times show as bands. Print the whole set together rather than one tiny part alone.
4. If bands remain, change ONE thing at a time on the letter: outer/inner wall order + AUX fan 40 % (support's advice, relayed by a user; bad for
   overhangs), then Arachne + Precise Wall (one user: helped a lot; another: did not), then "Smoothing wall speed along Z" (mixed reports).
5. **Lines on top faces** are a different defect from side bands. Our top pattern is already monotonic line. Ironing works on flat tops only, costs
   +41 min here and is untested on our PETG: try it on the letter first.
6. PETG: dry filament, low fan. One owner got reliable H2D PETG only after lowering temperature, fan and above all speed. So if the 200 mm/s
   infill looks rough, return to the stock 120/100 first (costs ~25 min).
7. Keep the prime tower: H2D oozes during changes. Users shrink it (20x20 mm or a lower "Filament prime volume"); with 13 changes there is little to gain.
8. Never load PETG or PLA while the chamber is still hot after ABS/ASA: CNC Kitchen had a hotend block twice that way.
9. Cut filament ends clean; short or tightly bent PTFE tubes are a reported cause of failed pull-back. Ours were shortened; corners were reached
   in a test, but watch for drag during long prints.

## §4 Map

- Printer: H2D, (address: private repo), firmware 01.04.20.00, LAN Only + Developer Mode. Serial and access code live only in the laser PC's
  the slicer's own config there: **never in the repo**.
- Black = AMS HT 128 → extruder 0 = right. Red = AMS HT 129 → extruder 1 = left. Print with `--map 128,129`. Toolhead front cover off.
- `scripts/lib/bambu/bambu.py` (`status | files | upload <f> | print <f> --map 128,129 | pause | resume | stop`) and `cam.py` (→ `cam.jpg`) run on
  the workshop PC:
  (access command: only in the private repo)
- `scripts/lib/bambu/pc/`: helpers, copies are already on that PC. They move/heat the printer, except the first two.
  `q.py` short status; `full.py` full status; `ld.py <ams> <ext> <temp> <jpg>` load (128 0 265 / 129 1 255); `flow.py` LEFT nozzle flow with photos;
  `hot.py` abort + 3 slow pushes, LEFT; `free0.py` the failed RIGHT-side attempt (reference only); `corners.py` reach test; `tofront.py` heat off, head to
  the door; `retry.py <param> <sec>` ams_control; `watch.py` watches only to layer 3 or an error. **For the `*lock` slices that is too early, extend it past the first black
  changes.** There is no right-side flow script and no all-in-one check yet.
- `scripts/lib/bambu/slice/slice_variants.py <out dir> [variant]` makes all variants in §2 on the Mac, never talks to the printer. Inputs lie beside it
  (`plate.3mf`, `m/p08/f1/f2.json`). Needs numpy, trimesh, manifold3d, shapely; current venv
  (temporary folder) is temporary; recreate it from `slice/requirements.txt`. Thursday: slice `letlock`, then `bambu.py upload`.
  None of the new slices is uploaded yet.
- `ornaments_build.py`: the models. The thin black cap of the letter is made in the slice script, not there. Windows CLI slicing crashes, use the Mac.
- Pictures for him: `handoffs/data/bambu-ref/unjam/`, drawn by `draw_steps.py` there on his photos in `../his-photos/`. Section of the lock: `lock-section.png`. Preview page: https://claude.ai/artifact/GYaAoR95R8LSUitqvnxqiP

### Temperatures (stock profiles, checked in the gcode 15.12)
- Nozzles: ABS 270 (first layer 260, range 240–280), PETG 250 (first layer 245, range 230–270). Chamber **50** (the owner 15.12, «давай 50 попробуем»; ABS profile says 65).
  Tried so far: 65 = red motor overloaded at layer 2; 45 = one perfect red layer, never longer. 50 is untested: watch the red feed; if it stalls, go back to 45.
  Set in `slice/f1.json`, the script copies it into the plate.
- Bed: ABS profile 90, PETG profile 70. Old fine3 = 90, because black touched the plate. New slices = **70**: only red PETG
  touches the plate and the slicer picks the bed from the first layer. Keep 70. The red first layer was proven at 90, not yet at 70: watch it.

### Signals (worked out from behaviour unless noted)
- Extruder `info` bit 0x2 = filament at the sensor. `temp`: low 16 bits actual, high 16 bits target. `extruder.state` bits 4–7 = active extruder.
- `ams_status`: 0/768 idle, 258 heating, 259/265 cutting, 262 push/flow check, 263 purge, 260 pulling back.
- 1801-8007 = red not flowing; 1800-8003 + HMS 0x18002000/0x20012 = black cannot be pulled out; 1801-8003 = the same for red;
  0300-801E = extruder motor overload; 07FF-8020 = extruder change failed.
- `G150.3` go to the waste chute, `G150.1`/`G150.2` wipe. Object area: Y up to 259 mm on these slices.

## §5 Open items
1. Thursday: free black (§0).
2. After the letter: does black ABS hold on red PETG? Only if not, propose black PETG (§0 Material).
3. One pre-flight command (load, flow photo, unload, load for both colours) and a right-side flow script. Write them when the printer can test them.
4. Own MCP server around `bambu.py` (his wish), not started.

## Sources (read 15.12)
- H2D banding: https://forum.bambulab.com/t/h2d-z-banding/167502 (pages 10, 21) · H2D PETG: https://forum.bambulab.com/t/bambulab-h2d-severe-petg-printing-issues/172331
- Prime tower: https://forum.bambulab.com/t/h2d-dual-nozzle-reduce-or-remove-prime-tower-with-similar-filaments/162234
- CNC Kitchen H2D test: https://www.cnckitchen.com/blog/i-tested-the-bambu-lab-h2d-and-its-more-than-i-expected
- Pull-back failures: https://forum.bambulab.com/t/ams-failed-to-pull-back-filament-error/29607 (search extract only)
- Bambu wiki refuses automated reading (HTTP 402); these three are known from search extracts only: filament/h2d-filament-config-limit,
  print-quality/severe-layer-artifacts, bambu-studio/parameter/ironing
