# baque-soundtouch

SoundTouch v2.3.3 fork for the [BAQUE](https://github.com/dobidu/baque) groovebox plugin.

Provides offline tempo-only time-stretch (WSOLA) via a CMake-friendly static library build.
Used as a FetchContent dependency in BAQUE Phase 4+ (Sample Engine).

## Usage (FetchContent)

```cmake
FetchContent_Declare(
    SoundTouch
    GIT_REPOSITORY https://github.com/dobidu/baque-soundtouch.git
    GIT_TAG        v1.0.0-baque
    GIT_SHALLOW    TRUE
)
FetchContent_MakeAvailable(SoundTouch)
target_link_libraries(YourTarget PRIVATE SoundTouch)
```

Then `#include <SoundTouch.h>` and use `soundtouch::SoundTouch`.

## License

LGPL v2.1 — see [NOTICE.md](NOTICE.md).
