# Moria 4.50 vs DEC M4.43

This diff is generated (I am lazy to write out all of this in markdown, gimme a break :) ) Moria 4.50 is quite a bit different to DEC's fork (4.43).  It carries on the older lineage while DEC modified and modernized the code on their end.

Below are the changes.  There is also a diff file in this repo as well as a VMS binary on the release page.

This `moria.exe` is **Moria 4.50** (`cur_version = 4.50`). It was linked `1986-01-12 20:57:07` with VAX/VMS Linker `04-00`.

* `cur_version` compiles to VAX F-float `0x00004190` (`4.5`) in `intro` (`**    Moria 4.50   **`), `game_version` (`Moria Version 4.50`), `save_char` (`Character saved. [Moria Version 4.50]`), and `get_char` (`CMPF R9, #4.5` and `CMPF R9, #4.0`).
* Credits still stop at `Version 4.0  : 01/20/85` / `V4.0  Source Release Version - RAK`. Koeneke never added a `V4.5` line.

Every diff across all source files is checked against Moria 4.50.

## Changed Files (16 of 37)

| File | Diff (`4.43` → `4.50`) | Changes |
| --- | --- | --- |
| `moria.pas` | +1 / -1 | Header version comment (`M4.40` → `4.50`) |
| `termdef.pas` | +8 / -53 | Drops VT200, 8-bit CSI, and `dvi$_devdepend`; single `SYS$GETDVI` (`item_code := 6`) |
| `include/constants.inc` | +9 / -13 | `cur_version=4.50`; drops `save_file_version` and RHM `SETMODE/SENSEMODE/XON`; `max_objects=344`, `max_obj_level=50`, `min_malloc_level=13`, regen `0.001/0.002/0.003`, `mnbase=0.010`, `bth_hit=20` |
| `include/create.inc` | +2 / -7 | `get_class`: prompt `'Choose a class (? for Help):'`, cursor col `31`, no `<Escape>` reroll |
| `include/creature.inc` | +25 / -5 | `make_attack`: drops RHM `find_flag`/`search_off`, keeps `case 24` (Drain Charges); `cast_spell`: keeps `case 17` (Drain Mana) |
| `include/files.inc` | +6 / -5 | `intro`: 21-`*` border, `'Moria '` (no `'M'`); `print_monsters`: `'eating food.'`, `'eating light source.'`, keeps `24: 'absorbing charges.'` |
| `include/io.inc` | +16 / -48 | Drops RHM `qiow_mode`/XON in `inkey`; keeps pre-VMS-4.0 `set_time`/`hibernate` pauses active in `inkey`/`inkey_delay`/`flush`; `get_paths` scans forward for `']'` |
| `include/magic.inc` | +4 / -3 | Swaps `case 17` (`create_food`) and `case 21` (`ident_spell`); one-time spell XP (`exp := exp + sexp; sexp := 0;`) |
| `include/misc.inc` | +2 / -2 | `check_pswd`: compares against decoded `password1`/`password2` from `wdata` instead of `'wizard789012'`/`'god456789012'` |
| `include/moria.inc` | +1 / -1 | Comments out `(* if ((rest mod 20) = 1) then sleep(1); *)` (pre-VMS-4.0) |
| `include/potions.inc` | +3 / -1 | Potion #18 (Gain Experience): `100000` XP cap |
| `include/prayer.inc` | +2 / -1 | One-time prayer XP (`exp := exp + sexp; sexp := 0;`) |
| `include/save.inc` | +26 / -18 | Uses `cur_version` (`4.50`), no `'M'` prefix, no `save_version > 4.2` branch, saves/restores `sexp` with `learned` |
| `include/spells.inc` | +3 / -2 | `recharge`: `randint(8) = 1` (vs `10`), `if (index(name,'^') = 0) then insert_str(name,' (%P1','^ (%P1')` (vs `insert_str(name,'(%P4','^(%P4')`) |
| `include/values.inc` | +422 / -403 | Exact binary dumps for `magic_spell` (186), `race` (8), `class` (6), `player_exp` (40), `gold_list` (18), `object_list` (344), `c_list` (275) |
| `include/wizard.inc` | +6 / -7 | `game_version`: `'Moria Version '` (no `'M'`), drops `M4.4` line, credits shifted up to rows `17..21` |

All 9 `macro/*.mar` files and the other 12 `include/*.inc` files match byte-for-byte. That includes `staffs.inc`, which already has `case 9: genocide` and `case 24: mass_genocide` in Moria 4.50.

## 1. Constants (`include/constants.inc`)

| Constant | Moria 4.50 | DEC M4.43 |
| --- | --- | --- |
| `cur_version` | `4.50` | `4.43` |
| `save_file_version` | absent (uses `cur_version`) | `4.4` |
| `IO$_SETMODE`, `IO$_SENSEMODE`, `TT2$M_XON` | absent | added by RHM for XON handling |
| `max_obj_level` | `50` | `40` |
| `max_objects` | `344` | `332` |
| `min_malloc_level` | `13` | `12` |
| `player$regen_faint` | `0.001` | `0.002` |
| `player$regen_weak` | `0.002` | `0.004` |
| `player$regen_normal` | `0.003` | `0.006` |
| `player$regen_mnbase` | `0.010` | `0.075` |
| `bth_hit` | `20` (1-in-20 auto-hit) | `12` (1-in-12 auto-hit) |

Identical across both: `IO$MOR_IOPAUSE=5`, `encrypt_seed1=1175191`, `encrypt_seed2=997551771`, `dun_*`, `store$*`, `obj_great=18`, `obj_std_adj=1.25`, `obj_std_min=7`, `obj_base_magic=20`, `obj_base_max=70`, `obj_div_special=7`, `obj_div_cursed=1.3`, `obj$lamp_max=15000`, `max_creatures=275`, `max_mons_level=40`, `max_malloc_chance=180`, `max_mon_mult=75`, `mon_nasty=50`, `min_malloc_td=4`, `min_malloc_tn=8`, `win_mon_appear=50`, `player_food_*`, `player$regen_hpbase=0.025`, `player_weight_cap=130`, `player_exit_pause=5`, `bth_lev_adj=3`, `bth_plus_adj=3`.

## 2. Code Diffs

1. **`termdef.pas`**: 4.50 runs a single `SYS$GETDVI` call (`item_code := 6`), 7-bit VT100 only, supporting `VT52`, `VT100`, `Teleray 10`, `ADM-3A`, `ADDS100`, `IBM3101`. 4.43 adds `dvi$_devdepend` / `dvi$_devdepend2`, 8-bit CSI detection, and `VT200` (`Set Terminal/Device=VT2xx`).
2. **`include/io.inc` & `include/moria.inc`**: 4.50 keeps the pre-VMS-4.0 QIO workarounds (`set_time(bintime:=IO$BIN_PAUSE); hibernate;` active in `inkey`, `inkey_delay`, `flush`; `sleep(1)` during resting commented out in `moria.inc`), has no RHM `qiow_mode` SENSEMODE/SETMODE XON calls, and scans forward from `i1 := 1` for `']'` in `get_paths`. 4.43 adds the `qiow_mode` XON handling in `inkey`, comments out `set_time`/`hibernate` in `inkey_delay`/`flush`, uncomments `if ((rest mod 20) = 1) then sleep(1);` in `moria.inc`, and flips `get_paths` to scan backward from `ptr_pathlen^` for `']'` or `'>'`.
3. **`include/creature.inc`**:
* `make_attack`: 4.50 has no `find_flag := false` / `if search_flag then search_off` on entry (added by RHM in 4.43). It keeps `case 24` (Drain Charges): calls `test_hit(10,level,0,pac+ptoac)`, drains all charges (`p1`) from a random staff/rod/wand (`tval in [55,60,65]`), heals the monster `5*p1`, prints `'Energy drains from your pack!'`. Removed in 4.43.
* `cast_spell`: 4.50 keeps `case 17` (Drain Mana). When `trunc(py.misc.cmana) > 0`, it prints `cdesc + 'draws psychic energy from you!'` and `cdesc + 'appears stronger...'`, drains `r1 := min(randint(level), py.misc.cmana)` mana, and heals the monster `5*trunc(r1)`. Removed in 4.43.


4. **`include/magic.inc` & `include/prayer.inc`**:
* `magic.inc` (`cast`): Spells #17 and #21 are swapped. 4.50 has `17: create_food;` and `21: ident_spell;`. 4.43 has `17: ident_spell;` and `21: create_food;`.
* Both files: 4.50 awards one-time spell/prayer XP (`exp := exp + sexp; prt_experience; sexp := 0;`). 4.43 awards repeatable `exp := exp + round(slevel/lev);`.


5. **`include/potions.inc`**: Case 18 (Gain Experience) caps XP gain at `100000` in 4.50 (`i1 := trunc(exp/2) + 10; if (i1 > 100000) then i1 := 100000; exp := exp + i1;`). 4.43 removes the cap.
6. **`include/spells.inc` (`recharge`)**: 4.50 rolls `if (randint(8) = 1) then` (12.5% break chance) and runs `if (index(name,'^') = 0) then insert_str(name,' (%P1','^ (%P1');`. 4.43 changes it to `if (randint(10) = 1) then` (10%) and `insert_str(name,'(%P4','^(%P4');`.
7. **`include/save.inc`**: 4.50 writes `cur_version` (`4.50`), drops the `'M'` prefix in messages, only branches on `if (save_version > 4.0)` (no `> 4.2`), and saves/restores `magic_spell[pclass, i1].sexp` alongside `learned` on non-upgraded saves.
8. **`include/create.inc` (`get_class`)**: 4.50 prompts `'Choose a class (? for Help):'`, moves cursor to `(21, 31)`, and has no `<Escape>` (`ord(s) = 27`) reroll branch.
9. **`include/files.inc`**:
* `intro`: 21-asterisk border (`'                         *********************'`) and `'**    Moria '` (no `'M'`).
* `print_monsters`: `22: 'eating food.'`, `23: 'eating light source.'`, `24: 'absorbing charges.'`. 4.43 rewrites 22–23 to `'eats food.'` / `'eats light source.'` and deletes 24.


10. **`include/misc.inc` (`check_pswd`)**: 4.50 checks `tpw` against `password1` / `password2` (decoded at startup from `wdata` via `bpswd`). 4.43 swaps them for literal `'wizard789012'` and `'god456789012'`.
11. **`include/wizard.inc` (`game_version`)**: 4.50 prints `'               Moria Version '` (no `'M'`), drops `M4.4  DEC Internal fixes - RHM`, and puts the author credits on rows `17..21` instead of `18..22`.

## 3. Data Tables (`include/values.inc`)

All 7 differing tables dumped byte-for-byte from Moria 4.50 (0 field errors):

1. **`magic_spell` (`0x016498`, 6×31 = 186 spells)**: 120 of 186 differ in `sexp` and `sfail` across Mage, Priest, Ranger, and Paladin. Mage #17 and #21 are swapped (`#17 = Create Food`, `#21 = Identify` in 4.50, matching `magic.inc`).
2. **`race` (`0x000200`, 8 races, 5 differ)**:
* Halfling: `bhitdie 6` (4.43: `7`)
* Gnome: `b_exp 1.25`, `bsav 12`, `bhitdie 7`, `infra 3` (4.43: `1.15, 14, 8, 4`)
* Dwarf: `b_exp 1.20` (4.43: `1.25`)
* Half-Orc: `b_exp 1.10` (4.43: `1.15`)
* Half-Troll: `b_exp 1.20` (4.43: `1.30`)


3. **`class` (`0x0030e8`, 6 classes, all 6 differ)**:
* Warrior: `m_exp 0.00`, `adj_hd 8`, `msrh 12`, `mfos 40`, `msav 20`, `madj_str 4` (4.43: `0.05, 5, 10, 45, 15, 3`)
* Mage: `m_exp 0.30`, `adj_hd 0`, `mdis 30`, `mfos 35`, `mbth 35`, `mbthb 25`, `madj_str -4`, `madj_wis 0`, `madj_con -2` (4.43: `0.20, 1, 35, 30, 45, 35, -1, 1, -1`)
* Priest: `adj_hd 3`, `msrh 15`, `mfos 35`, `msav 30` (4.43: `2, 12, 40, 25`)
* Rogue: `adj_hd 6`, `mfos 18`, `madj_str 2` (4.43: `4, 20, 1`)
* Ranger: `m_exp 0.40`, `adj_hd 4`, `msrh 20`, `mfos 25`, `madj_str 1` (4.43: `0.50, 3, 16, 35, 0`)
* Paladin: `m_exp 0.35`, `adj_hd 6`, `msrh 12` (4.43: `0.40, 5, 10`)


4. **`player_exp` (`0x016388`, 40 levels, levels 37–40 differ)**:
* 4.50: `1500000, 2500000, 5000000, 9999999`
* 4.43: `1000000, 1500000, 2000000, 5000000`


5. **`gold_list` (`0x00df90`, 18 entries, 17 costs differ)**:
* 4.50: `3, 4, 5, 6, 8, 10, 11, 12, 14, 16, 18, 20, 24, 28, 35, 40, 70, 140`
* 4.43: `1, 3, 4, 5, 6, 8, 10, 12, 15, 18, 20, 24, 30, 40, 60, 80, 100, 200`


6. **`object_list` (`0x004c4c`, 344 objects vs 332 in 4.43)**:
* 4.50 has 14 extra duplicate spawn-weight entries (removed in 4.43): `+2` Ration of Food, `+2` Elvish Waybread, `+2` Scroll of Identify, `+2` Scroll of Light, `+2` Scroll of Trap Detection, `+2` Scroll of Door/Stair Location, `+1` Staff of Summoning, `+1` Staff of Darkness.
* 4.50 is missing `Staff of Genocide` and `Staff of Mass Genocide` (added in 4.43).
* 173 matched objects differ in `level` (`max_obj_level = 50` in 4.50 vs `40` in 4.43).


7. **`c_list` (`0x00e884`, 275 creatures, 56 differ)**:
* Creature #18: `'White Worm mass'` (`w`) in 4.50 vs `'IBM Sales rep'` (`i`) in 4.43.
* Spell bit `0x10000` (Drain Mana) on 29 monsters in 4.50 (stripped in 4.43); Necromancer `spells` `0x5762` vs `0x5763`.
* Attack type `24` (`24 5 0d0`, Drain Charges) on Lich, King Lich, Emperor Lich, and Balrog in 4.50 (stripped in 4.43).
* Higher Hit Dice in 4.50 on 28 late-game monsters (Dragon Flies, Young/Mature/Ancient Dragons, Necromancer, Xorn, Wraiths, Sorcerer, King Vampire, Emperor Wight, King/Emperor Lich, Balrog `350d8` vs `300d8`).


Static tables (byte-for-byte identical): `inventory_init` [105], `owners` [18], `store_choice` [156], `store_buy` [6], `rgold_adj` [64], `background` [128], `player_title` [240], `player_init`, `door_list` [3], `store_door` [6], `trap_lista` [18], `trap_listb` [19], `colors` [67], `mushrooms` [29], `woods` [41], `metals` [31], `rocks` [52], `amulets` [39], `syllables` [153], `wdata`, `mush`, `scare_monster`, `rubble`, `up_stair`, `down_stair`.


## 4. Help File (`moriahlp.hlp`)

One line-wrap diff in the entire 61 KB file: `map is broken up into sectors, each containing up to 44  rows  by / 99 columns.` vs reflowed `...by 99 / columns.`.
