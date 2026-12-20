# Open-Sony-RM-SS300

The Sony RM-SS300 uses Sony's SIRC protocol and mixes three different variants: **12-bit**, **15-bit**, and **20-bit**.

Since the SIRC protocol is **LSB-first**, for every command I have included both the **LSB-first** value (`(Subdevice << 12) | (Device << 7) | Command`) and the **bit-reversed** value for libraries that transmit **MSB-first** (such as ESPHome's `remote_transmitter.transmit_sony`).

## External buttons

| Button name | Protocol variant | Hex code (LSB-first) | Hex code (MSB-first) |
| --- | --- | --- | --- |
| TV I/O | TV-dependent | — *(varies by TV)* | — *(varies by TV)* |
| SLEEP | 12-bit | `0x860` | `0x061` |
| I/O | 12-bit | `0x815` | `0xA81` |
| FUNCTION | 12-bit | `0x669` | `0x966` |
| 1 | 20-bit | `0x39D00` | `0x00B9C` |
| 2 | 20-bit | `0x39D01` | `0x80B9C` |
| 3 | 20-bit | `0x39D02` | `0x40B9C` |
| SOUND FIELD | 15-bit | `0x486E` | `0x3B09` |
| 4 | 20-bit | `0x39D03` | `0xC0B9C` |
| 5 | 20-bit | `0x39D04` | `0x20B9C` |
| 6 | 20-bit | `0x39D05` | `0xA0B9C` |
| BAND | 12-bit | `0x68F` | `0xF16` |
| 7 | 20-bit | `0x39D06` | `0x60B9C` |
| 8 | 20-bit | `0x39D07` | `0xE0B9C` |
| 9 | 20-bit | `0x39D08` | `0x10B9C` |
| DISPLAY | 12-bit | `0x874` | `0x2E1` |
| >10 | 20-bit | `0x39D0D` | `0xB0B9C` |
| 10/0 | 20-bit | `0x39D09` | `0x90B9C` |
| ENTER (Keypad) | 20-bit | `0x39D0C` | `0x30B9C` |
| P.MODE | 20-bit | `0x49D2B` | `0xD4B92` |
| AUDIO | 20-bit | `0x49D64` | `0x26B92` |
| ANGLE | 20-bit | `0x49D65` | `0xA6B92` |
| SUBTITLE | 20-bit | `0x49D63` | `0xC6B92` |
| \|<< (Prev) | 20-bit | `0x39D30` | `0x0CB9C` |
| >>\| (Next) | 20-bit | `0x39D31` | `0x8CB9C` |
| << (Rewind) | 20-bit | `0x39D33` | `0xCCB9C` |
| >> (Fast Forward) | 20-bit | `0x39D34` | `0x2CB9C` |
| PLAY/SELECT | 20-bit | `0x49D32` | `0x4CB92` |
| PAUSE | 20-bit | `0x49D39` | `0x9CB92` |
| STOP | 20-bit | `0x49D38` | `0x1CB92` |
| TITLE | 20-bit | `0x49D1A` | `0x58B92` |
| Up (^) | 20-bit | `0x39D78` | `0x1EB9C` |
| DVD MENU | 20-bit | `0x49D1B` | `0xD8B92` |
| VOL + | 12-bit | `0x812` | `0x481` |
| Left (<) | 20-bit | `0x39D7A` | `0x5EB9C` |
| ENTER (Navigation) | 20-bit | `0x39D7C` | `0x3EB9C` |
| Right (>) | 20-bit | `0x39D7B` | `0xDEB9C` |
| VOL - | 12-bit | `0x813` | `0xC81` |
| DVD DISPLAY | 20-bit | `0x49D54` | `0x2AB92` |
| Down (v) | 20-bit | `0x39D79` | `0x9EB9C` |
| RETURN | 20-bit | `0x49D0E` | `0x70B92` |
| MUTING | 12-bit | `0x814` | `0x281` |

## Internal buttons

| Button name | Protocol variant | Hex code (LSB-first) | Hex code (MSB-first) |
| --- | --- | --- | --- |
| REPEAT | 20-bit | `0x49D2C` | `0x34B92` |
| CLEAR | 20-bit | `0x49D0F` | `0xF0B92` |
| SLOW< | 20-bit | `0x49D60` | `0x06B92` |
| SLOW> | 20-bit | `0x49D61` | `0x86B92` |
| TIME | 20-bit | `0x49D28` | `0x14B92` |
| DVD SETUP | 20-bit | `0x49D53` | `0xCAB92` |
| AMP MENU | 15-bit | `0x4877` | `0x7709` |
| TEST TONE | 12-bit | `0x94A` | `0x529` |
| DIMMER | 12-bit | `0x84D` | `0xB21` |
| CENTER + | 12-bit | `0x954` | `0x2A9` |
| REAR + | 12-bit | `0x94E` | `0x729` |
| WOOFER + | 12-bit | `0x956` | `0x6A9` |
| MONO/STEREO | 12-bit | `0x6A1` | `0x856` |
| CENTER - | 12-bit | `0x955` | `0xAA9` |
| REAR - | 12-bit | `0x94F` | `0xF29` |
| WOOFER - | 12-bit | `0x957` | `0xEA9` |
| NAME | 20-bit | `0x39D5B` | `0xDAB9C` |
| TV VOL + | TV-dependent | — *(varies by TV)* | — *(varies by TV)* |
| TV CH + | TV-dependent | — *(varies by TV)* | — *(varies by TV)* |
| MEMORY | 12-bit | `0x68E` | `0x716` |
| TV VOL - | TV-dependent | — *(varies by TV)* | — *(varies by TV)* |
| TV CH - | TV-dependent | — *(varies by TV)* | — *(varies by TV)* |
| TV/VIDEO | TV-dependent | — *(varies by TV)* | — *(varies by TV)* |