# Items, shops, equipment

## Item records (`C8:2BF4`)

`C8:299F` maps an item id (1-0x200) to its record offset: `((id - 1) & 0xFF) * 0x25`, plus 0x2500 for ids above
0x100 (the multiply is 8-bit, so the two halves sit 0x2500 apart). Record (0x25 bytes):

| off | size | what |
|---|---|---|
| 0x00 | 3 | price in Fol |
| 0x05 | 2 | attack (weapons; Épée longue 15, Sabre 50) |
| 0x07 | 2 | who can equip: bit `id - 1` per character (Ratix bit 0, accessories 0x0FFF) |
| 0x0F | 2 | defence (armour, shield, helmet, boots) |
| 0x23 | 1 | slot: 0 none, 1 weapon, 2 bow, 8 armour, 9 shield, 0x0A helmet, 0x0B boots, 0x0C accessory |
| 0x24 | 1 | ? (0x64 on most gear) |

Other bytes are set per slot (weapon 0x06-0x14, armour 0x15-0x20, accessories most of them): not mapped.
Names: names8 id `0x1387 + id` (`tools/item_list.py`).

## Shops (`C6:F251`)

`open_shop n` (scene op 43) puts n in `$077A`; `CA:C41D` copies shop n's wares to `$7F:B200` (low bytes) /
`$7F:B440` (high bytes). `C6:F251 + n * 2`: offset (from `C6:F251`) of the list, u16 item ids, 0-terminated.
36 lists (0-35): food, herbs, gear (4/7/10/13/16/20/22/28), gems, instruments (18), skill sets (19), boots (23).

## Equipment and SP in the character record

Record `$7E:6FE1 + r * 0x100` (`notes/text/scene_syscalls.md`): `+0x9C` seven u16 item ids (bit 8 the ninth):
weapon, armour, shield, helmet, boots, accessory, accessory, the Équiper menu's order. `+0xD8` SP.

## Savoirs

Levels: `$7E:84E1 + r * 0x40 + savoir`, a byte each (low nibble, op 66/67), r the record (the menu's `$0667` slot
xor 4: the fighters come after the reserve). Names: labels8 `0xF80C + savoir`; help: menu16 `0xFBF4 + savoir`.

The Savoirs screen lists them at `$7E:070A` (an id a byte, bit 7 hidden, bit 6 shown only with a level, 0xFF the
end), built from `C6:EAE9` per character (`$0669`, `CA:D382`); two a row, `$06B5` the cursor's place (up / down 2).
A raises the savoir a level for its SP (`+0xD8`); the cost grows each level (Biologie 12, 22, 32). B goes back to
the main menu.

Sets: a guild master's choice (scene 22 on map 104, 24 on 98, 32 on 105, 54, 57, 69...) takes `sys.l[0]` Fol and
sets a story flag; the savoirs show once their set's flag is on (each char's own style, 0x27-0x2F, always):

| flag | Fol | savoirs |
|---|---|---|
| 61 | 300 | Botanique, Minéralogie, Cordon bleu |
| 62 | 600 | Biologie (PV + 10 x NV²), Outils, Solfège |
| 63 | 1200 | Psychologie (PM + NV²), Piété, Folklore |
| 64 | 100 | Esthétisme, Expert, Stoïcisme (Constitution) |
| 65 | 200 | Sens de l'humour, Sens du danger, Persévérance (Cran) |
| 66 | 300 | Efficacité, Ondes radio, Obstination (lower SP costs) |
| 67 | 600 | Couteau (Force), Siffler, Dessin, Marathon (Endurance) |
| 68 | 1200 | Doigté (Agilité), Écriture (Agilité), Domptage |
| 69 | 5000 | Interprétation, Haut fourneau, Technoscience |
| 70 | 1000 | Onde de choc, Impact aérien, Volte face |
| 71 | 2000 | Riposte, Feinte, Concentrer |
| 72 | 20000 | Combos |

Shops sell sake under the same names (Ichinokura, Senchû, Yaegaki Mu: items 0x107-0x109), not sets.
