# Sample photos

Twelve RAW photos from a Fujifilm XF10, shared under
[CC0 1.0](LICENSE) by the Lysarkiv author. You may use them for anything,
without asking and without credit.

The files are not in git. They are attached to the
[`photos-1` release](https://github.com/lysarkiv/sample-raws/releases/tag/photos-1).
Check each download against [`SHA256SUMS`](SHA256SUMS):

```
shasum -a 256 -c SHA256SUMS
```

Lysarkiv's README screenshots are taken from these photos with
`docs/tools/readme-shots/` in the Lysarkiv repository.

## What changed from the camera's files

- The camera's internal serial number is replaced with zeros (`exiftool`).
- Nothing else. The dates, exposure and the camera's own preview are kept.
- The files contain no GPS data and no owner or copyright fields.
- Each file was checked to decode the same as the camera's original in
  Lysarkiv (`cargo xtask raw-corpus --also`).

## The photos

| File | Taken | ISO | Aperture | Shutter | Subject |
|---|---|---|---|---|---|
| DSCF0289.RAF | 2026-07-17 | 200 | f/5 | 1/150 | Mosaic wall and a wooden door |
| DSCF0299.RAF | 2026-07-17 | 200 | f/6.4 | 1/500 | Shuttered window in a sandstone wall |
| DSCF0338.RAF | 2026-07-17 | 200 | f/7.1 | 1/200 | Scooter by a pale wall (vertical) |
| DSCF0347.RAF | 2026-07-17 | 200 | f/11 | 1/200 | Narrow lane, one side in shade |
| DSCF0352.RAF | 2026-07-17 | 200 | f/16 | 1/200 | Painted rock on a hazy headland |
| DSCF0354.RAF | 2026-07-17 | 200 | f/9 | 1/200 | Cliffs and a deep blue sea |
| DSCF9887.RAF | 2025-07-01 | 800 | f/13 | 1/500 | Forest path with hard shadows (vertical) |
| DSCF9909.RAF | 2025-07-01 | 800 | f/16 | 1/550 | Dune grass, pines and blue sky |
| DSCF9936.RAF | 2025-07-01 | 800 | f/5.6 | 1/250 | Jellyfish in seaweed, close up |
| DSCF9953.RAF | 2025-07-01 | 800 | f/14 | 1/400 | Backlit shells on wet sand ripples |
| DSCF9957.RAF | 2025-07-01 | 800 | f/16 | 1/680 | Low sun over wet ripples |
| DSCF9970.RAF | 2025-07-01 | 800 | f/9 | 1/550 | Calm sea with a smooth sky gradient |

All were taken with the fixed 18.5 mm lens. Each file is about 43 MB.
