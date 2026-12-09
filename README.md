# prelude.lv2

`prelude.lv2` is a simple wavetable-based church organ as an LV2 plugin, similar to [toccata.lv2](https://github.com/sfztools/toccata.lv2) but with only 2 controls akin to crescendo pedals for flues and reeds.
**Still very much a work in progress**.

To do -- jointly with [toccata.lv2](https://github.com/sfztools/toccata.lv2):
- Add some simple reverb to sfizz and integrate a slider here so it sound better standalone
- Work on the wavetables: better management of attack, randomization, panning, etc...

## Building

Requires CMake 3.19+ and a C++17 toolchain. `libsfizz` is fetched automatically via `CPM.cmake` and linked statically into `prelude.lv2` (no pre-installed `libsfizz` required):

```bash
export CPM_SOURCE_CACHE="${HOME}/.cache/CPM" # optional, reuses downloads across builds
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
```

- **Use a pre-installed `libsfizz` package/SDK:** pass `-DCPM_USE_LOCAL_PACKAGES=ON` (and `-DCMAKE_PREFIX_PATH=/path/to/sfizz-sdk` if installed outside standard system prefixes).
- **Build against a local `sfizz` checkout:** pass `-DCPM_sfizz_SOURCE=/path/to/sfizz` (or `-DSFIZZ_GIT_TAG=<tag-or-branch>`).
