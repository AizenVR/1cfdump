# 1cfdump

IL2CPP dump archive.

## Contents

The full dump is stored in `1cfdump.zip` (20,659,005 bytes) because several
extracted files exceed GitHub's web-upload limit and the archive contains
binary assemblies.

Extracted, the archive contains 77 files (196,548,568 bytes), including:

- `dump.cs`
- `il2cpp.h`
- `script.json`
- `stringliteral.json`
- `global-metadata.dat`
- `DummyDll/` — dummy assemblies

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

SHA-256 of `1cfdump.zip`:

```text
a89385768afe5f5a1d72d47089eb98fdb63dacdacdff53ef935e5ffaf5f43fd7
```

SHA-256 of `libs.tar.xz`:

```text
342052dd91e7fde5ecee56d3059f02baba60730eb0e26f10d0d1ac87d5a63a4e
```
