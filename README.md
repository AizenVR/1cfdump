# 1cfdump

IL2CPP dump archive — CounterFlame 1.5.1.

## Contents

The full dump is stored in `1cfdump-1.5.1.zip` (23,128,127 bytes) because
several extracted files exceed GitHub's web-upload limit and the archive
contains binary assemblies.

Extracted, the archive contains 82 files (205,183,331 bytes) under
`dump-1.5.1/`, including:

- `dump.cs`
- `il2cpp.h`
- `script.json`
- `stringliteral.json`
- `catalog.json`
- `global-metadata.dat`
- `DummyDll/` — dummy assemblies
- `INDEX.md`, `maps.txt`, `SHA256SUMS`

## Native libraries

The ARM64 native libraries are stored in `libs.tar.xz` (20,886,504 bytes)
because `libil2cpp.so` alone exceeds GitHub's web-upload limit. Extract with
`tar -xJf libs.tar.xz`. Contents:

| File | Size (bytes) | SHA-256 |
| --- | ---: | --- |
| `libs/libil2cpp.so` | 69,896,768 | `e14be63ef1ab86a3a96c93e8da8818eb004a33a7e4f3f90c49d95ab8f8120e21` |
| `libs/libmain.so` | 6,082,312 | `ca272e3b692521095254eb9bed12087ab27cfad69cc1e9e31695607e0974db37` |
| `libs/libunity.so` | 18,507,088 | `8aca04cb908edc288d8b7eb332e317d57324ac3baff5e74d5e402afb869bfc5b` |

## Integrity

SHA-256 of `1cfdump-1.5.1.zip`:

```text
eec6e93b0bb26fedde17c76d8dfadd99bdf5bd113d0abed742e783ab50717360
```

SHA-256 of `libs.tar.xz`:

```text
7befde766d26452795acd9a2f1428a26171a45fdae089ce5cdd9f3a57301b3ac
```
