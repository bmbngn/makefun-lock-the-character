# Character lock in 6 steps: 5-view sheet, ref weight 0.7, voice-first lip-sync, -18dB duck

[![make.fun · u-jackxyz72-lock-the-character-lock-the-look-5384e976](https://make.fun/badge/u-jackxyz72-lock-the-character-lock-the-look-5384e976.svg)](https://make.fun/bounty/u-jackxyz72-lock-the-character-lock-the-look-5384e976?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-lock-the-character-lock-the-look-5384e976)
[![make.fun rank](https://make.fun/badge/u-jackxyz72-lock-the-character-lock-the-look-5384e976/bmbngn/makefun-lock-the-character/rank.svg)](https://make.fun/bounty/u-jackxyz72-lock-the-character-lock-the-look-5384e976/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-lock-the-character-lock-the-look-5384e976)
[![make.fun reward](https://make.fun/badge/u-jackxyz72-lock-the-character-lock-the-look-5384e976/bmbngn/makefun-lock-the-character/reward.svg)](https://make.fun/bounty/u-jackxyz72-lock-the-character-lock-the-look-5384e976?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-lock-the-character-lock-the-look-5384e976)

One reusable AI-video formula, written by `main.py` to
`/output/entry.txt`, that keeps an original animated character
recognisable in every shot with one steady voice and a polished
finish. Six numbered steps, each with defaults a first-time creator
can type today:

1. **Sheet** — front/side/back/three-quarter plus 6 expressions in
   flat light; identity anchors (face shape, hair silhouette+hex,
   outfit items, palette hexes, head:body ratio) frozen and pasted
   verbatim into every prompt.
2. **Shot template** — slots for anchors, action, set, camera+lens,
   light, style tokens, and a negative prompt.
3. **Continuity** — one seed family, sheet as image reference at
   weight 0.7 on every shot, LoRA/adapter where supported, reused
   wardrobe/prop/set references, cuts on movement with matched
   eyeline and screen direction.
4. **Voice first** — one cloned voice profile, all lines generated
   before animating at ≤2.5 words/sec, mouth lip-synced to final
   audio (never dubbed after), ambience bed per location, music
   ducked -18dB under dialogue, SFX only on visible action.
5. **Finish** — denoise → deflicker → 2x upscale → interpolate to
   24fps; export 1080p H.264 CRF16 sRGB.
6. **Fix** — drift, flicker and lip drift each paired with the one
   knob to move.

## Run

```sh
python3 main.py
cat /output/entry.txt
```

No dependencies beyond the Python 3 standard library. The program
asserts the gate (UTF-8, 1–1000 characters, not only whitespace)
before writing.

## Design

- **Verbatim anchors** are the cheapest consistency device: drift
  usually starts as paraphrase, so the anchor block is copy-pasted,
  never reworded.
- **Ref weight 0.7** is a deliberate middle — 1.0 leaks the sheet's
  flat pose into action, below 0.5 the outfit changes between cuts —
  and gives the troubleshooting step a known default to raise from.
- **Order matters twice:** voice before animation (mouth animated to
  final audio), and deflicker before upscale (upscaling first bakes
  flicker in larger).

## License

MIT — see [LICENSE](LICENSE).
