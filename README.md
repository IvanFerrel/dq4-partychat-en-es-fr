# Dragon Quest IV DS · Party Chat in English, Spanish & French

The Japanese and mobile versions of *Dragon Quest IV: Chapters of the Chosen* let you talk to your party, but the Western DS release removed it.
This patch restores **party chat** to the **USA DS ROM** in **all three of its languages**: English, Spanish and French.

While walking, press **B** (or choose *Talk* with nobody in front of you) and a party member comments on where you are. Lines depend on the location, the story progress, the time of day and who is in your party.

## Screenshots

The same lines in the three languages:

<table>
<tr><th>English</th><th>Español</th><th>Français</th></tr>
<tr><td><img src="docs/alena_en.jpg" width="270"></td><td><img src="docs/alena_es.jpg" width="270"></td><td><img src="docs/alena_fr.jpg" width="270"></td></tr>
<tr><td><img src="docs/borya_en.jpg" width="270"></td><td><img src="docs/borya_es.jpg" width="270"></td><td><img src="docs/borya_fr.jpg" width="270"></td></tr>
<tr><td><img src="docs/maya_en.jpg" width="270"></td><td><img src="docs/maya_es.jpg" width="270"></td><td><img src="docs/maya_fr.jpg" width="270"></td></tr>
</table>

## Requirements

| | |
|---|---|
| ROM | `Dragon Quest IV - Chapters of the Chosen (USA) (En,Fr,Es).nds` |
| Size | 134,217,728 bytes |
| SHA-1 | `b9132b77597bfeb8f4162b4ee51d87b4f92edc41` |

Patched ROM SHA-1: `cddbd1a2e0368d7f34292a34c9d32e78250d2757`

## How to apply

1. Open **xdelta UI**, **Delta Patcher** or **xdelta3**.
2. Patch: `DQ4_partychat_EnEsFr.xdelta`
3. Source: your clean USA ROM.
4. Apply and play.

The language follows your DS or emulator firmware setting (in DeSmuME: *Config → Firmware → Language*).

## Notes

- Alena, Kiryl and Borya keep their **Zamoksvan accent** in Spanish and French, as in the official DS translations.
- Existing save files work.
- The Square Enix / ArtePiazza splash screens are shorter and skippable, and the ESRB online notice is removed (inherited from the original party chat patch).
- Tested in game on DeSmuME and melonDS (standalone and as RetroArch cores).

## How it was made

- Party chat code from **scbroede**'s patcher (overlay 38, arm9/y9 and overlay 16 changes), applied to the USA ROM.
- Party chat text (`data/MESS/{en,es,fr}/b05xxxxx.mpt`) from **GoldieLeGenie**'s DQIV-Recompiled project.
- Files rebuilt into the USA ROM without touching the rest of the game.

## Credits

- **scbroede** – party chat code: [dq4-partychat-patcher](https://github.com/scbroede/dq4-partychat-patcher)
- **GoldieLeGenie** – English, Spanish and French party chat text: [DQIV-Recompiled](https://github.com/GoldieLeGenie/DQIV-Recompiled)
- **Ivan Ferrel** – three-language integration and testing

Shared with the permission of scbroede and GoldieLeGenie. Thank you both!

## Legal

Unofficial fan patch, not affiliated with Square Enix or ArtePiazza. *Dragon Quest* is a trademark of Square Enix.
No ROM is included: you need your own copy of the game.
