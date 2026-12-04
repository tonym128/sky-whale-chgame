# Third-party notices

SKY WHALE SALVAGE (CHGame Edition) is proprietary (see [LICENSE.txt](LICENSE.txt)).
The compiled game binaries also contain the following third-party code, which stays
under its own licence. These notices must ship with every copy of the game binaries
or the `.chgame` cartridge.

| Component | Where it comes from | Licence |
| --- | --- | --- |
| CHGame library (boot, buttons, audio, saves) | CHGame board package `CHGame:ch32v` 0.4.1, `libraries/CHGame`, Copyright 2026 bateske | Apache License 2.0 |
| CHGfx graphics library | same package, `libraries/CHGfx`, Copyright 2026 bateske | MIT |
| Board support, startup code and CH32 peripheral drivers | same package, `cores/arduino` and `system/` | MIT, as stated by the package |
| Arduino core API files (for example `HardwareSerial`, `Print`, `Stream`, `WString`, `abi.cpp`, `wiring_*`) | same package, `cores/arduino`, derived from the Arduino core | GNU Lesser General Public License 2.1 or later |
| C and C++ runtime | `riscv-none-embed-gcc` 8.2.0 with newlib-nano | GCC Runtime Library Exception; newlib's BSD-style licences |
| CHGame Web Emulator (`emu/CHGame_Emulator.*`) | `chgame_emulator`, Copyright 2026 joyrider3774 (<https://github.com/joyrider3774/chgame_emulator>) | MIT |
| SDL3 (linked into the web emulator) | Simple DirectMedia Layer 3.4.2 (<https://libsdl.org>) | zlib License |

The full licence texts are in the CHGame board package (`~/.arduino15/packages/CHGame/hardware/ch32v/0.4.1/`)
and at <https://github.com/bateske/CHGame>.

## LGPL components: relinking

The Arduino core API files are licensed under the LGPL 2.1 and are statically linked
into the game. As that licence requires, anyone who received the game may ask the author
for the game's object files. These let you relink the game with a modified version of
those LGPL files. The offer stands for three years from the date you received the game.
The LGPL source itself is available in the CHGame board package.

## Apache License 2.0 notice (CHGame library)

```
CHGame library
Copyright 2026 bateske

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this
file except in compliance with the License. You may obtain a copy of the License at
http://www.apache.org/licenses/LICENSE-2.0. Unless required by applicable law or agreed
to in writing, software distributed under the License is distributed on an "AS IS"
BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
```

## MIT License (CHGfx)

```
Copyright (c) 2026 bateske

Permission is hereby granted, free of charge, to any person obtaining a copy of this
software and associated documentation files (the "Software"), to deal in the Software
without restriction, including without limitation the rights to use, copy, modify,
merge, publish, distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so, subject to the following
conditions:

The above copyright notice and this permission notice shall be included in all copies
or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED,
INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A
PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT
HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF
CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE
OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

## MIT License (CHGame Emulator)

```
Copyright (c) 2026 joyrider3774

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
