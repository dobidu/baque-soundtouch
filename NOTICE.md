# SoundTouch Fork (R&D-TS)

SoundTouch audio processing library
Copyright (c) Olli Parviainen 2001-2022
License: GNU Lesser General Public License v2.1 or later
Source: https://codeberg.org/soundtouch/soundtouch (v2.3.3)

## Modifications

- CMake build restructured for FetchContent compatibility (`CMakeLists.txt` rewritten)
- Upstream SoundTouch build system (Autotools, MSVC projects) not included
- Source files: pure C++ path only (no SIMD enables in v1.0.0-baque)
- BPMDetect not included (not needed for BAQUE sample engine)

## License Text

This library is free software; you can redistribute it and/or modify it
under the terms of the GNU Lesser General Public License as published by
the Free Software Foundation; either version 2.1 of the License, or
(at your option) any later version.

Full license: https://www.gnu.org/licenses/lgpl-2.1.html

## BAQUE Integration

BAQUE (GPLv3) links this library as a static dependency.
GPLv3 is compatible with LGPL v2.1+ — consumers receive LGPL source rights
for this fork and GPLv3 rights for BAQUE code.
