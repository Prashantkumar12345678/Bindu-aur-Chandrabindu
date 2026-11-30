# HI03H11_L01_S01 · बिन्दु और चंद्र बिन्दु (SwiftPAL FLN game)

```
HI03H11_L01_S01/      the game - this is the only folder that is deployed (vercel.json outputDirectory)
  index.html          page + engine + lesson data (card JSON inlined)
  card.json           the same lesson data
  assets/Images       word pictures (obj_*) + the night scene (scn_raat)   (WebP)
  assets/Frog         मेंढक की छलाँग art   (WebP)
  assets/Audio        voiceovers + sound effects (WAV in .ogg names, as in the S05 engine)
  assets/UI, MatraRunner   Swifty, buttons, celebration; the engine's runner art
_tools/   _masters/   _backup/          dev-side only (not in git, not deployed)
```

- **Run:** `cd HI03H11_L01_S01 && python3 -m http.server 8766`, then open http://127.0.0.1:8766/ (add `?nav=1` for the screen navigator). Open it over http, not by double-clicking.
- **Change content:** edit `_tools/build_skill_HI03H11_L01_S01.py` (words, screens, every VO line), then run `_tools/rebuild.sh`.
- **Engine:** `_tools/engine/` holds the S05 «मात्राओं की रेल» engine. This lesson's own code is in `hi03_modules.js` (PAIR_LISTEN, FROG_JUMP, the mic) and `hi03_styles.css`; the hot-air balloons replace the train inside `train_modules.js` (search `[HI03]`).
- **Masters:** `_masters/docs/` (VO recording list, image prompt sheet), `_masters/images/generated_originals/` (the generated art before its white background was removed), `_masters/voiceovers/` (put studio WAVs here).
- **Recording VO:** copy the studio file to `HI03H11_L01_S01/assets/Audio/<id>.ogg` (the same id; WAV or Ogg), delete that id from `_tools/_placeholder_vo.txt`, then run `_tools/rebuild.sh`.
- **Backups:** `_backup/` holds the first वाक्य बनाइए try, the rail game repo it came from, and the S05 assets and scripts this lesson removed.
- **Animation / SFX:** `_masters/docs/Image_Prompts_HI03H11_L01_S01.xlsx` has the art prompts, the frog sprite-sheet prompts (sheet "Animation (sprite sheets)") and the sound list (sheet "SFX"). A sprite sheet dropped into `HI03H11_L01_S01/assets/Frog/` (`frog_idle_sheet`, `frog_jump_sheet`, `frog_fall_sheet`) is picked up by the next `_tools/rebuild.sh`. Until then the frog moves by CSS.
