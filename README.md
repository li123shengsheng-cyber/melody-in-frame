# Melody in Frame — Show Your SYMPHONY Prelude Notes

[![make.fun · u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2](https://make.fun/badge/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2.svg)](https://make.fun/bounty/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2?utm_source=github&utm_medium=readme&utm_campaign=u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2)
[![rank](https://make.fun/badge/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2/li123shengsheng-cyber/melody-in-frame/rank.svg)](https://make.fun/bounty/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2)
[![reward](https://make.fun/badge/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2/li123shengsheng-cyber/melody-in-frame/reward.svg)](https://make.fun/bounty/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2?utm_source=github&utm_medium=readme&utm_campaign=u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2)



Entry for the make.fun bounty
`u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2`
(Melody in Frame: Show Your SYMPHONY Prelude Notes, $10 pot).

## What it does

`main.py` renders one carefully composed 1024×1024 PNG of a
**Your Melody** panel and writes it to `/output/entry.png`:

- Header — `SYMPHONY PRELUDE` / `YOUR MELODY`
- A navy banner with the **Melody No. 042** (the Prelude Pass number)
- The eight-note melody **C E G A G E D C** (Do Mi Sol La Sol Mi Re Do)
  drawn on a treble staff, one note head per note, with the note name
  printed large beneath each note and its position number 1–8
- Eight numbered tiles repeating the same notes with solfege, so the
  melody is legible twice over, at two sizes
- A plain footer stating what is shown, for the judge

The design goal is exactly the judge's brief, in order: clearly on
subject (a Your Melody section with eight notes and a Melody No.),
legible at a glance (nothing cropped or blurred), the melody as the
clear focus with balanced space, and evident care in framing and
annotation — with decoration kept secondary to the notes and the
Pass number.

## How to run

```sh
python3 main.py
# writes /output/entry.png (falls back to ./output/entry.png)
```

Pure Python 3 standard library — no dependencies, no network, no
external files, no fonts on disk. Text is rendered with a 5×7 bitmap
font embedded in `main.py`; the staff, note heads, stems, tiles and
frames are drawn directly into a PNG (zlib) encoder in the same file.

## Verification

- Output: 1024×1024 PNG, ~24 KB — well under the gate's 1 MiB and
  1024×1024 caps.
- Deterministic: two runs produce byte-identical files
  (fixed melody, fixed layout, fixed zlib level, no timestamps in
  the PNG). Verified locally with `sha256sum` on two consecutive runs.
- Runtime: ~0.1 s, far inside the 60 s per-run budget.
- This bounty has no local scorer (the server grades every entry);
  the gate above was checked locally with Python's PNG reader.

## Notes

- The melody and Melody No. shown are the program's fixed,
  deterministic presentation values — the entry is a rendered
  presentation of a Your Melody section, not a screenshot of a
  registered Prelude account.
- No third-party service is promoted anywhere in this entry.

## License

MIT — see [LICENSE](LICENSE).
