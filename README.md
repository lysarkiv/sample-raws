# Lysarkiv sample RAWs

RAW files used to test [Lysarkiv](https://github.com/lysarkiv), a RAW photo
editor. The app's tests and demo download them from here, check each file
against `SHA256SUMS`, and use them as fixtures.

## What is here

- `rawdb/`: nine sample files published by the [DNGLab RawDB](https://rawdb.dnglab.org)
  under CC0 1.0, with RawDB's set records (`*-rawdb-set.json`) and the
  published sizes and SHA-256s. See [`rawdb/README.md`](rawdb/README.md) for
  where each file comes from.
- `photos/`: twelve Fujifilm XF10 photos under CC0 1.0, attached to the
  `photos-1` release rather than kept in git. See
  [`photos/README.md`](photos/README.md).

## Adding photos

Every file here must be free to share:

- the person adding it owns the photo, and it is shared under CC0 1.0;
- GPS, camera and lens serial numbers, and owner or copyright fields are
  removed (for example with `exiftool`), and Lysarkiv still opens the file;
- no people who could be recognised;
- each file is listed in `SHA256SUMS` with a short record of where it comes
  from, like the RawDB files;
- files stay under 100 MB each.
