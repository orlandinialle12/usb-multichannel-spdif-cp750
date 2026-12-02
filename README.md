# USB multichannel to S/PDIF converter for a Dolby CP750 (XMOS + CS8406)

A 3D-printed box that turns a 6-channel USB audio interface into three S/PDIF stereo pairs, built from off-the-shelf boards. I use it to feed the digital input of a Dolby CP750 cinema processor from a PC.

![Inside the box (3D render)](images/01_open_iso.png)

*Images are Fusion 360 renders, not photos of the finished box.*

## How it works

```
PC --USB--> XMOS XUF216 (USB to I2S) --I2S--> 3x CS8406 boards (I2S to S/PDIF, RCA out) --> Dolby CP750
```

- **XMOS board:** DIYINHK XUF216 USB-I2S, seen by the PC as an 8-channel USB audio interface.
- **Three green CS8406 boards** (Taidacent, RCA output): one per stereo pair.
- **Clock divider (planned/being tested):** the CS8406 boards need 256fs MCLK, while the XMOS gives 512fs at 44.1/48 kHz. A 74AC74 used as a divide-by-2 fixes this at 44.1/48 kHz (it must be bypassed at 88.2/96 kHz).
- **5 V to 3.3 V module** powering the XMOS side.
- **Enclosure:** 172 x 112 x 27 mm, printed in 3D (base, lid, four TPU feet).

## Status: works, with known limits

- 44.1 kHz / 24 bit and 96 kHz / 16 bit play fine. At 48 kHz the signal froze in my tests without the divider.
- **Rare dropouts:** about once per 1-2 hours all three pairs drop for under one second; the CP750 briefly loses the audio format and recovers by itself. The cause is not known yet. Suspects: MCLK ratio, power supply and grounds, signal edges on the XMOS pins (4 mA drivers driving three boards).
- **S/PDIF is not true AES/EBU.** S/PDIF is about 0.5 Vpp, 75 ohm, unbalanced; AES/EBU is about 2-7 Vpp, 110 ohm, balanced. The CP750 manual says a direct connection may work but can drop out. A proper balanced output stage (transformer or driver) is planned and not tested yet.
- PCM only: no decoding of Dolby, DTS or Atmos.

## Files

| Folder | Content |
|---|---|
| `manual/` | Bilingual (Italian / English) build manual with wiring tables, assembly steps, troubleshooting and the test log |
| `stl/` | `base.stl`, `lid.stl`, `feet_TPU_x4.stl` (feet in TPU) |
| `images/` | Fusion 360 renders |

## Not included

Drivers, firmware, datasheets and documentation from XMOS, DIYINHK, Cirrus Logic and Dolby are not included here. Download them from the makers' sites.

## Feedback welcome

If you know what causes the dropouts, or you have tried a balanced AES/EBU output on these boards, please open an issue.

## License

Documentation, models and images: [Creative Commons BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (credit the author, non-commercial use only, share alike). Hobby project, no warranty. It is not affiliated with or endorsed by the makers of the boards or components mentioned.
