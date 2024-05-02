List of addresses for various aspects of Ham Ham Heartbreak

## Functions

| Address    | Description                           |
|:----------:|:--------------------------------------|
| `080000C0` | Entry point                           |
| `080000FC` | Interrupt handler                     |
| `080001A4` | Game main function                    |
| `080E55F8` | ArcTan2                               |
| `080E55FC` | CpuFastSet                            |
| `080E5600` | CpuSet                                |
| `080E5604` | Div                                   |
| `080E5608` | DivRem                               |
| `080E5610` | LZ77UnCompReadNormalWrite16bit (VRAM) |
| `080E5614` | LZ77UnCompReadNormalWrite8bit  (WRAM) |
| `080E5618` | ObjAffineSet                          |
| `080E561C` | Sqrt                                  |
| `080E5620` | VBlankIntrWait                        |


## Data

| Address    | Description                                                   |
|:----------:|:--------------------------------------------------------------|
| `03003E60` | Seems to be a `SoundArea` struct?                             |
| `03007FF0` | Sound buffer address (pointer to a `SoundArea`? Seems like it |
| `03007FF8` | Interrupt check flag                                          |
| `03007FFC` | Interrupt vector buffer pointer                               |
| `0846A188` | String table (dunno the format yet)                           |

- Why do the strings have 0xCB in them to denote spaces (or hyphens?). AFAIK, this doesn't match up with any encoding, so is this bespoke string handling?
  - We assume so, since strings like gossip-P will have the '-P' encoded as 0xCB 0x1B, so at the moment I assume this is string handling to signify adding a '-' and 'p' to the text handler (wild guess for now).
