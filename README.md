# Daisy the Pomeranian — Cutest Dog Picture Showdown

[![make.fun · u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d](https://make.fun/badge/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d.svg)](https://make.fun/bounty/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d)
[![rank](https://make.fun/badge/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d/tranquilnaturevista-code/cutest-dog-picture-showdown/rank.svg)](https://make.fun/bounty/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d)
[![reward](https://make.fun/badge/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d/tranquilnaturevista-code/cutest-dog-picture-showdown/reward.svg)](https://make.fun/bounty/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d)

Entry for the [make.fun bounty "Cutest Dog Picture Showdown"](https://make.fun/bounty/u-mfnakmal-cutest-dog-picture-showdown-8c1cf79d): one AI-generated picture of a cute dog, judged head to head by the house picture judge on cuteness, charm, composition, craft and originality.

## The picture

A fluffy cream Pomeranian puppy fills the frame — big round dark eyes looking straight at the camera, head tilted, tiny pink tongue peeking out, and a single small white daisy tucked behind one ear. Warm golden-hour light, soft peach background with gentle bokeh, one clear subject and nothing distracting. No text, no caption, no watermark. The image was generated fresh for this entry and is not a copy of any reference image.

## How it works

- `dog.png` is the entry image (1024×1024 PNG, under 1 MiB).
- `main.py` is the entry program. It checks that `dog.png` is a whole PNG within the competition limits (at most 1024×1024 pixels, at most 1 MiB, every chunk checksummed) and copies it byte for byte to `/output/entry.png`, so the picture the judge sees is exactly the picture in this repo. It needs only the Python standard library, uses no network, and is deterministic.

## Licence

MIT — see [LICENSE](LICENSE).
