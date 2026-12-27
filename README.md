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

The ARM64 native libraries are stored in `libs.tar.xz` (20,585,772 bytes)
because `libil2cpp.so` alone exceeds GitHub's web-upload limit. Extract with
`tar -xJf libs.tar.xz`. Contents:

| File | Size (bytes) | SHA-256 |
| --- | ---: | --- |
| `libs/libil2cpp.so` | 68,659,208 | `cf7e9d2be7ede817d2b2214f23a27067a3595cd2f22e4069225d17819510eef1` |
| `libs/libmain.so` | 6,082,312 | `ca272e3b692521095254eb9bed12087ab27cfad69cc1e9e31695607e0974db37` |
| `libs/libunity.so` | 18,531,664 | `308fa96a27f57a12304de90bcd9bbaa275b1523634f2e4ecec7a17b301fd6c0f` |

## Integrity

SHA-256 of `1cfdump-1.5.1.zip`:

```text
eec6e93b0bb26fedde17c76d8dfadd99bdf5bd113d0abed742e783ab50717360
```

SHA-256 of `libs.tar.xz`:

```text
342052dd91e7fde5ecee56d3059f02baba60730eb0e26f10d0d1ac87d5a63a4e
```
