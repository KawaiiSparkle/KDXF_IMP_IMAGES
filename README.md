# KDXF_IMP_IMAGES

Stock partition dumps for iFLYTEK learning tablets (Unisoc). The archives hold the
partitions needed to unbrick a tablet, root it or generate a TWRP device tree;
`system`, `vendor`, `product` and `super` are not included.

English | [简体中文](README.zh-CN.md)

## File names

`{ToB|ToC}_{model}_{platform}_{note}.zip`

- `ToB` classroom edition, `ToC` retail edition.
- `_note` is optional: `nonboot` means no boot partition; `RECs` marks a recovery set
  split into two archives to stay under the Git LFS warning threshold (>100 MB).

The zips are LZMA2 (7-Zip-Zstandard). All images sit at the top level of the archive;
a GitHub Actions workflow patches the raw images on push.

## Verify

`SHA256SUMS` lists the SHA-256 of every zip:

```bash
sha256sum -c SHA256SUMS
```

## Use

- **Unbrick**: restore the images with the vendor's download tool. You may need to
  rename the raw image back to its partition name after flashing.
- **Root**: fork [TomKing062/action_big_resign_with_magisk](https://github.com/TomKing062/action_big_resign_with_magisk),
  run the workflow with the archive URL (for example
  `https://github.com/KawaiiSparkle/KDXF_IMP_IMAGES/raw/refs/heads/main/<file>.zip`),
  then flash the `boot` partition from the produced `resign.zip`.
- **TWRP**: use the stock recovery to generate a TWRP device tree and build your own.

## Coverage

Retail (ToC):

- T310: Q10
- T710 (ud710): T10, T20, TX20 (A10, Q20, C10 series), SA30 (Q30, P30), SA30Pro
  (S30, S30D), CK10AIR (Lumie10), X3Pro (CB30), X2Pro, Z1
- T760 (ums9620): T30Lite (SE50), T90Lite (DE30Pro), S30Turbo (CA30PRO),
  P30Turbo (CA30PRO), Lumie10Pro (CK10)

Classroom (ToB), T710 (ud710): C6, C6Plus, C6S, C8Pro, C8Air, C8hPro, E8h.

## Issues

Open an issue for a takedown request or a missing model.
