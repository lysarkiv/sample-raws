# RAW fixture provenance

These nine files are exact samples published by the DNGLab RawDB under CC0
1.0. The public set records are committed beside the fixtures, and RawDB's
[sample contribution policy](https://github.com/dnglab/dnglab/blob/main/CONTRIBUTE_SAMPLES.md)
requires submitters to own their images and license every sample set under CC0.
The set records do not identify the uploaders, so this repository makes no more
specific authorship claim.

| Local file | RawDB set/path | Published size | Published SHA-256 |
|---|---|---:|---|
| `pentax-k10d-iso100.pef` | [`Pentax/K10D`](https://rawdb.dnglab.org/api/sets/Pentax/K10D): `raw_modes/PENTAX K10D_RAW_ISO_100.PEF` | 9,561,139 | `e35ae4154a468be3154f5f462e884ba5941f010d3e8f23d347fbec14809f44d3` |
| `fujifilm-x-pro2-iso500-compressed.raf` | [`Fujifilm/X-Pro2`](https://rawdb.dnglab.org/api/sets/Fujifilm/X-Pro2): `compressed/X-Pro2_ISO_500_Bitdepth_14_26 MiB.RAF` | 26,801,696 | `9502fddca2d32341999e52c9aa7f5f47b32a03468b26b8fe54880c72a496cf5a` |
| `fujifilm-gfx-50r-iso100-compressed.raf` | [`Fujifilm/GFX 50R`](https://rawdb.dnglab.org/api/sets/Fujifilm/GFX%2050R): `compressed/GFX 50R_ISO_100_Bitdepth_14_50 MiB.RAF` | 52,148,704 | `35109fc20a849026c43c47674902431ef5a2d54b09b616995263dc75df17912f` |
| `nikon-z-50-iso250-12bit-lossless.nef` | [`Nikon/Z 50`](https://rawdb.dnglab.org/api/sets/Nikon/Z%2050): `raw_modes/NIKON Z 50_Large_ISO_250_12bits_Lossless.NEF` | 26,472,394 | `b25081cf9adcd51fec020b6d227ff094bc0327cbd26d76bad7e1dee3fb4c034a` |
| `nikon-z-50-iso250-14bit-lossless.nef` | [`Nikon/Z 50`](https://rawdb.dnglab.org/api/sets/Nikon/Z%2050): `raw_modes/NIKON Z 50_Large_ISO_250_14bits_Lossless.NEF` | 31,261,568 | `5e93735923229117abee2779d81f114f180f361e8ae553c9dd9bdaaedb0d9e02` |
| `canon-eos-10d.crw` | [`Canon/EOS 10D`](https://rawdb.dnglab.org/api/sets/Canon/EOS%2010D): `raw_modes/EOS 10D.CRW` | 7,787,330 | `b0730eb3a67cc2281a32e0b2ee104199246928d954a68b7e5b72366514c73d02` |
| `canon-eos-5d-mark-ii-iso800.cr2` | [`Canon/EOS 5D Mark II`](https://rawdb.dnglab.org/api/sets/Canon/EOS%205D%20Mark%20II): `raw_modes/Canon EOS 5D Mark II_ISO_800_RAW.CR2` | 27,110,065 | `12b3ad6aed9fbcd19ba3bfffcd0769aa5a041d610205eee840bf4b2c420dffae` |
| `canon-eos-5d-iso400.cr2` | [`Canon/EOS 5D`](https://rawdb.dnglab.org/api/sets/Canon/EOS%205D): `raw_modes/Canon EOS 5D_ISO_400.CR2` | 12,841,893 | `b30089172973388d03e192a14a63f750e22914dfc01db5713b6b3bce3c9baeee` |
| `apple-iphone-16-pro-max-proraw.dng` | [`Apple/iPhone 16 Pro Max`](https://rawdb.dnglab.org/api/sets/Apple/iPhone%2016%20Pro%20Max): `raw_modes/Apple_iPhone16_pro_max_ljpeg_by_procam.dng` | 10,218,436 | `5a65e5bf3d68e336e1ea98a2ee0828c7e9c0805d03f8c6aea7c8f9c070e79b03` |

Download endpoints:

- <https://rawdb.dnglab.org/api/download/Pentax/K10D/raw_modes/PENTAX%20K10D_RAW_ISO_100.PEF>
- <https://rawdb.dnglab.org/api/download/Fujifilm/X-Pro2/compressed/X-Pro2_ISO_500_Bitdepth_14_26%20MiB.RAF>
- <https://rawdb.dnglab.org/api/download/Fujifilm/GFX%2050R/compressed/GFX%2050R_ISO_100_Bitdepth_14_50%20MiB.RAF>
- <https://rawdb.dnglab.org/api/download/Nikon/Z%2050/raw_modes/NIKON%20Z%2050_Large_ISO_250_12bits_Lossless.NEF>
- <https://rawdb.dnglab.org/api/download/Nikon/Z%2050/raw_modes/NIKON%20Z%2050_Large_ISO_250_14bits_Lossless.NEF>
- <https://rawdb.dnglab.org/api/download/Canon/EOS%2010D/raw_modes/EOS%2010D.CRW>
- <https://rawdb.dnglab.org/api/download/Canon/EOS%205D%20Mark%20II/raw_modes/Canon%20EOS%205D%20Mark%20II_ISO_800_RAW.CR2>
- <https://rawdb.dnglab.org/api/download/Canon/EOS%205D/raw_modes/Canon%20EOS%205D_ISO_400.CR2>
- <https://rawdb.dnglab.org/api/download/Apple/iPhone%2016%20Pro%20Max/raw_modes/Apple_iPhone16_pro_max_ljpeg_by_procam.dng>

The Pentax and Fujifilm files were acquired on 2026-08-18, the Nikon Z 50
files on 2026-12-01 (#274), and the Canon files (EOS 10D, EOS 5D Mark II,
EOS 5D) on 2026-12-01 and 2026-12-02 (#275), and the Apple iPhone 16 Pro
Max ProRAW DNG on 2026-12-02 (#279). The Z 50's set record is
`nikon-z-50-rawdb-set.json`, each Canon body's is
`canon-<body>-rawdb-set.json`, and the iPhone's is
`apple-iphone-16-pro-max-rawdb-set.json`. Verify the committed bytes from
this directory with:

```sh
shasum -a 256 -c SHA256SUMS
```

The fixtures exercise the durable loader with Pentax Bayer PEF, Fujifilm
X-Trans RAF, Fujifilm Bayer RAF, Nikon Bayer NEF (the Z 50's two bit
depths, both lossless, shot on the NIKKOR Z DX 16-50mm kit lens at 20 mm,
whose in-file distortion polynomial the loader applies) and Canon Bayer CR2
(the EOS 5D Mark II's 14-bit and the EOS 5D's 12-bit lossless JPEG) inputs.
They do not establish broad camera compatibility or production RAW quality.

All but the CRW and the iPhone DNG are fixtures of the validated bodies
(`raw_loader::VALIDATED_BODIES`, #275).

A body is validated in one of two ways, and a test
(`the_manifest_is_cc0_pinned_and_covers_every_validated_body` in
`xtask/src/raw_corpus.rs`) fails if one has neither:

- **An in-repo fixture**, listed here and in `SHA256SUMS`, whose develop is
  pinned in `crates/raw-loader/tests/raw_loader.rs` and so checked by
  `cargo test`. Used for the first bodies and for anything the tests need
  offline.
- **A pinned corpus entry** (#281): a CC0 file in `xtask/raw-corpus.json`
  with `"expect": "validated"` and a `develop` pin (process 4, developed
  dimensions and FNV-1a checksum), kept out of git and checked by
  `cargo xtask raw-corpus`, which fails on a pin mismatch. The Canon EOS-1D
  Mark III, 20D, 30D, 5D Mark III and 6D (CR2) and the Fujifilm X-Pro1,
  XF10 and GFX 50S (RAF) are validated this way, so their roughly 200 MB of
  samples do not grow the repository.

The corpus identifies a file by its sha256, not its URL. Each entry records
its RawDB path and licence (only `CC0 1.0` is accepted), and the runner tries
mirrors first, each holding files as `{base}/{sha256}.{ext}` (the cache's own
layout): `--source BASE` (repeatable), then `$LYSARKIV_RAW_CORPUS_SOURCE`
(whitespace-separated), then the manifest's `mirrors`, then RawDB. A future
CC0 samples repository (for example GitHub release assets) only needs its base
URL added to `mirrors`. A mirror must hold the same CC0 bytes; anything else
fails the sha256 check. The Canon CR2 frames are the
sensor crop the file records, the camera JPEG's image area (5D Mark II 168,56
5616x3744; 5D 100,39 4368x2912); Canon's in-file lens data is not read.

The Canon EOS 10D CRW (ISO 200, f/5.9, 1/91 s, 24 mm, 3088x2056 developed) is the one fixture of the
**Opens** tier: a camera rawler decodes as a Bayer mosaic that develops fully
with rawler's colour matrix and no in-file lens corrections (Canon's are not
read; of the makers whose are, only Fujifilm's apply to bodies that are not
validated), and that the Info panel marks "Camera not validated". Its develop
is pinned too (FNV-1a `df1fa24b00b09dbb`, process 4) so a change to the
generic path is seen, but that does not make the body validated.

The Apple iPhone 16 Pro Max DNG (Apple ProRAW written by a third-party
camera app, ISO 50, 4032x3024, orientation normal, no embedded preview) is
the **Opens**-tier LinearRaw fixture (#279): three demosaiced 16-bit
channels with black 0, white 65535, the DNG's colour matrices and
`BaselineExposure` −1.258 EV. Its process 4 develop is pinned (FNV-1a
`a4ae403e4d378c5f`), and its regions and binned levels are checked against
it.

The isolated `spikes/raw-region/` experiment also uses the first three sources for
LibRaw 0.22.2 metadata/full-half discovery, exact cropbox core/seam evidence,
scene-linear range, decoder/demosaic cancellation, and accounted memory. It
writes no region, readback, tile, or derived image.

Durable as-shot development (process 3: highlight reconstruction and the
residual X-Trans demosaic) pins the complete finite RGB-f32 output, not only
the source bytes. The X-Pro2 frame is the 6000x4000 RAF crop
(`RawImageCropTopLeft` 21,16), not rawler's 5920x4038 active area. Its process
2 (nearest-shell X-Trans) checksum, `38dbfa6d9d98c5be`, stays pinned by
`earlier_processes_keep_their_development`; Bayer output is the same under
processes 2 and 3. The Z 50 frames are the maker note's CropArea (16,8
5568x3712), the camera JPEG's image area. The Canon references,
like the others in this table, are process 4:

| Fixture | Developed dimensions | FNV-1a RGB-f32 checksum | Per-channel minimum | Per-channel maximum |
|---|---:|---:|---|---|
| Pentax K10D | 3872x2592 | `3a98ecacccbbbccc` | `[-0.053466164, 0.000095111114, -0.008226205]` | `[1.149774, 1.1652029, 1.1561121]` |
| Fujifilm X-Pro2 | 6000x4000 | `8831a71f3749e65d` | `[-0.04773248, 0.0029939609, -0.2781525]` | `[0.6354682, 1.4542991, 0.6488439]` |
| Fujifilm GFX 50R | 8256x6192 | `1b76efc6e88a8d1b` | `[-0.24397561, -0.07089579, -0.114919856]` | `[2.0662582, 1.9839982, 2.2406652]` |
| Nikon Z 50, 12-bit | 5568x3712 | `8f04d0917f842801` | `[-0.08700316, -0.053651363, -0.030907221]` | `[2.273182, 2.4644115, 2.3053136]` |
| Nikon Z 50, 14-bit | 5568x3712 | `3ec5fa87ae43457d` | `[-0.18608917, 0.00032047252, -0.09735006]` | `[2.3702285, 2.4536746, 2.1114872]` |
| Canon EOS 5D Mark II | 5616x3744 | `2b1cfc6bf8af3da4` | `[-0.23912722, -0.021338962, -0.11386618]` | `[3.0966663, 2.4688349, 0.9124853]` |
| Canon EOS 5D | 4368x2912 | `d2f8fce70f5471cf` | `[-0.058134742, -0.002310315, -0.022965297]` | `[1.0437214, 1.0932182, 1.0858933]` |

Tests pin the exact IEEE-754 bit patterns for these minima, maxima, their
per-channel ranges, the checksums, and repeat development. These are developed
working-space results after decode, scaling, interpolation/demosaic, as-shot
white balance, and calibration, not untouched sensor mosaic data. Every reviewed
fixture has at least one channel maximum above `1.0`; the fixture test asserts
that recoverable highlight headroom explicitly.
