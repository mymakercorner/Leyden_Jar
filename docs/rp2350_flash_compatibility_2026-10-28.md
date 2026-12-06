# RP2350-compatible QSPI flash chips

Oct 28, 2026 · Rico

## Summary

Raspberry Pi officially supports any 3.3 V SPI NOR flash up to 16 MB that has the standard 03h read, but its boot code
runs fast quad mode only on three families: Winbond W25Q (the default), Renesas/Adesto AT25SF and ISSI IS25LP. Puya
P25Q64SH, Boya BY25Q64ES and Fudan FM25Q64 are not listed by Raspberry Pi, but their datasheets show they work with the
default Winbond boot code. GigaDevice GD25Q64E and Zetta ZD25Q64D need a different boot code.

- **Officially supported, quad:** Winbond W25Q, Renesas/Adesto AT25SF, ISSI IS25LP.
- **Compatible with the default boot code (datasheet-checked):** Puya P25Q64SH, Boya BY25Q64ES, Fudan FM25Q64.
- **Needs non-default boot code:** GigaDevice GD25Q64E, Zetta ZD25Q64D (added 4 Nov 2026).
- **Not checked:** Macronix, XTX, Zbit, XMC.
- **Tested on V2 prototypes (6 Dec 2026):** Winbond W25Q64JVSSIM, Boya BY25Q64ESSIG and Puya P25Q64SH-SUH all pass
  with the QMK/ChibiOS firmware (bootrom read modes, every reset path, erase/program); see "Prototype test results".

For Leyden Jar V2 (8 MB, 3.3 V), the cheapest compatible part is the Puya P25Q64SH-SSH-IT at $0.76 in SOP-8, against
$7.16 for the current Winbond in XSON 4x4. At 4 MB it is the Boya BY25Q32ESTIG at $0.42; the Pico 2's Winbond W25Q32RV
is the small-package choice (XSON 2x3, $3.90). Upstream QMK doesn't support the RP2350 yet
([qmk_firmware#25881](https://github.com/qmk/qmk_firmware/issues/25881)), so the V2 firmware port will choose its boot
code anyway.

## What decides compatibility

Raspberry Pi's official rule
([Hardware design with RP2350](https://pip-assets.raspberrypi.com/categories/1214-rp2350/documents/RP-008280-DS-2-hardware-design-with-rp2350.pdf),
section 3.3 "Supported flash chips"): the RP2350 can run from any flash that supports the 03h serial read with 24-bit
addressing, "which includes most 25-series flash devices". To be programmable through the bootrom it must also accept
02h (page program), 05h (status read), 06h (write enable) and 20h (4 kB sector erase). 16 MB (128 Mbit) is the largest
size it supports. Fast quad mode is a firmware matter: the boot code ("boot stage 2") has to enable it for the chip in
use.

1. The bootrom probes the flash with the `03h` serial read at about 1 MHz and loads the boot stage 2 code from it.
2. The boot stage 2 code then enables quad mode: it reads the status register and, if the Quad Enable (QE) bit is off,
   writes it.
3. From then on the RP2350 executes from flash with `EBh` quad I/O reads in continuous mode.

Raspberry Pi ships these boot stage 2 variants for the RP2350 in
[pico-sdk](https://github.com/raspberrypi/pico-sdk/tree/master/src/rp2350/boot_stage2):

| pico-sdk boot code | Written for | How it sets QE |
| --- | --- | --- |
| [`boot2_w25q080`](https://raw.githubusercontent.com/raspberrypi/pico-sdk/master/src/rp2350/boot_stage2/boot2_w25q080.S) (default) | Winbond W25Q | `01h` with two data bytes `00h, 02h` (QE = bit 1 of status register 2) |
| [`boot2_at25sf128a`](https://raw.githubusercontent.com/raspberrypi/pico-sdk/master/src/rp2350/boot_stage2/boot2_at25sf128a.S) | Adesto/Renesas AT25SF128A | `31h` with `02h` (writes status register 2 alone) |
| [`boot2_is25lp080`](https://raw.githubusercontent.com/raspberrypi/pico-sdk/master/src/rp2350/boot_stage2/boot2_is25lp080.S) | ISSI IS25LP080D | `01h` with `40h` (QE = bit 6 of the only status register) |
| `boot2_w25x10cl` | Winbond W25X10CL | dual-I/O part, no quad |
| [`boot2_generic_03h`](https://raw.githubusercontent.com/raspberrypi/pico-sdk/master/src/rp2350/boot_stage2/boot2_generic_03h.S) | "Anything which responds to 03h serial read" | no quad; pico-sdk puts it at about 3x slower than quad XIP |

In this doc, **officially supported** means Raspberry Pi ships boot code written for that chip family, or uses the
family on its own RP2350 board: the [Pico 2](https://datasheets.raspberrypi.com/pico/pico-2-datasheet.pdf) uses a
Winbond W25Q32RV. **Compatible** means the chip's datasheet shows that one of those boot codes sets its QE bit
correctly. **Needs custom boot code** means none of them does, so a small boot stage 2 change is needed.

## Compatibility by family

Any 3.3 V chip up to 16 MB with the 03h read and the four programming commands is officially supported in plain serial
mode. The table is about fast quad mode: which boot code sets the chip's Quad Enable (QE) bit, checked against each
datasheet.

| Family (3.3 V) | Example 8 MB part | How the datasheet sets QE | Boot code that works | Status |
| --- | --- | --- | --- | --- |
| Winbond W25Q (JV, RV) | W25Q64JVXGIM | 01h + 2 bytes writes status registers 1 and 2; QE = bit 1 of SR2 | pico-sdk default (`boot2_w25q080`) | **Officially supported**: the default boot code is written for it; the [Pico 2](https://datasheets.raspberrypi.com/pico/pico-2-datasheet.pdf) uses a W25Q32RV and the [minimal design](https://pip-assets.raspberrypi.com/categories/1214-rp2350/documents/RP-008280-DS-2-hardware-design-with-rp2350.pdf) a W25Q128JVS |
| Renesas/Adesto AT25SF | AT25SF128A (16 MB) | 31h writes SR2; QE = bit 1 | pico-sdk `boot2_at25sf128a` | **Officially supported** (boot code written for the AT25SF128A) |
| ISSI IS25LP | IS25LP080D (1 MB) | 01h writes the single SR; QE = bit 6 | pico-sdk `boot2_is25lp080` | **Officially supported** for the IS25LP080D; other densities not checked |
| Puya P25Q64SH | P25Q64SH-SSH-IT | 01h + 2 bytes writes SR0 and SR1, "to be backward compatible"; QE = S9, default 0 ([datasheet V1.5](https://www.puyasemi.com/download_path/%E6%95%B0%E6%8D%AE%E6%89%8B%E5%86%8C/Flash%20%E8%8A%AF%E7%89%87/P25Q64SH_Datasheet_V1.5.pdf), p. 35) | pico-sdk default | Compatible, not listed by Raspberry Pi |
| Boya BY25Q64ES | BY25Q64ESSIG | SR2 can be written by 01h or 31h; QE default 0 ([datasheet Rev 2.9](https://dfsimg1.hqewimg.com/group6/M00/06/85/wKhk6WpQPxKAblswAEnnmtKnVYs835.pdf), pp. 17 and 29) | pico-sdk default | Compatible, not listed by Raspberry Pi |
| Fudan FM25Q64 | FM25Q64AI3 | 01h takes 8 or 16 data bits; QE = S9, default 0; an 8-bit write clears QE ([datasheet Ver 1.0](https://mt-system.ru/upload/8.pdf), pp. 13 and 23) | pico-sdk default (it sends 16 bits) | Compatible, not listed by Raspberry Pi |
| GigaDevice GD25Q64E | GD25Q64ETIGR, GD25Q64EQIGR | 01h writes SR1 only and is ignored unless CS# rises after 8 bits; QE = S9 via 31h, default 0 ([datasheet Rev 1.4](https://www.gigadevice.com.cn/Public/Uploads/uploadfile/files/20220714/DS-00484-GD25Q64E-Rev1.4.pdf), pp. 13 and 19) | **Not** the default. The AT25SF128A boot code uses the same 31h write and should fit, but that is untested | Needs non-default boot code |
| Zetta ZD25Q64D | ZD25Q64DSIGT | 01h writes SR1 only and is not executed unless CS# rises after 8 bits; QE = S9 via 31h; status registers ship as 00h ([datasheet](https://datasheet.lcsc.com/datasheet/pdf/cc7cb1d7611dcd5a83b8f58cf15444c9.pdf?productCode=C55199021), pp. 11-12, 26 and 73) | **Not** the default. The AT25SF128A boot code (35h read, 31h write, EBh with M5-4 = 10, 2 mode + 4 dummy clocks) matches the datasheet but is untested | Needs non-default boot code |
| Macronix MX25L, XTX XT25F, Zbit ZB25VQ, XMC XM25QH | — | not checked: datasheets not obtained | serial mode only until checked | Unverified |
| 1.8 V parts (W25Q64JW, GD25LQ64E, ...) | — | — | — | Not usable on Leyden Jar V2: its QSPI runs at 3.3 V |
| Anything above 16 MB (W25Q256, ...) | — | — | — | Not supported: the RP2350 uses 24-bit addressing, 16 MB maximum |

**Confidence (added 4 Nov 2026).** The default boot code reads SR2 with `35h` and compares it with exactly `02h`,
writes `06h` + `01h 00h 02h` if needed, polls `05h`, then reads with `EBh`, mode byte `A0h` (M5-4 = 10) and 4 dummy
clocks at 75 MHz (`PICO_FLASH_SPI_CLKDIV` 2 at 150 MHz). No RP2040 or RP2350 board using Boya or Fudan flash was found,
so both ratings rest on datasheets only.

- **Boya BY25Q64ES: high.** Every step is described Winbond-style (Rev 2.9, pp. 15, 29, 36); all SR2 bits ship as 0, so
  SR2 reads exactly `02h` after the first boot; fast read up to 120 MHz.
- **Fudan FM25Q64: medium.** Every step matches (`EBh` with 4 dummy clocks, 104 MHz), but the only datasheet found is a
  third-party copy (Ver 1.0) with copy errors, and SR2 also holds the DRV1/DRV0 drive bits (factory value not stated)
  and a read-only ERR bit. A non-zero DRV makes the first boot rewrite SR2 to 100% drive (harmless); a set ERR bit
  makes the boot code rewrite the status registers on every boot.

Winbond's -IM parts, like the current U1, leave QE off from the factory. That doesn't matter, because the default boot
code sets it. Raspberry Pi also warns that a chip must leave continuous-read mode on the bootrom's reset sequence, or the
RP2350 can't recover after a reset without a power cycle. Check this on the first prototype by pressing RUN while the
board stays powered.

## Read clock limits and the bootrom's own read mode

Added 13 Nov 2026. Maximum clock per read command:

- Puya P25Q64SH,
  [datasheet V1.5](https://www.puyasemi.com/download_path/%E6%95%B0%E6%8D%AE%E6%89%8B%E5%86%8C/Flash%20%E8%8A%AF%E7%89%87/P25Q64SH_Datasheet_V1.5.pdf)
  p. 8, table 5-3-1 (2.3-3.6 V, -40 to +85 °C).
- Boya BY25Q64ESSIG,
  [datasheet Rev 2.9](https://dfsimg1.hqewimg.com/group6/M00/06/85/wKhk6WpQPxKAblswAEnnmtKnVYs835.pdf) p. 70,
  table 8.7 (2.7-3.6 V, -40 to +85 °C, 30 pF load). The 105 °C and 125 °C grades allow 108 MHz and 90 MHz (`03h`).
- Winbond W25Q64JV: about 50 MHz for `03h` (not re-checked here).

| Read command | Puya P25Q64SH | Boya BY25Q64ES |
| --- | ---: | ---: |
| `03h` read (fR) | **55 MHz** (clock high and low at least 8 ns each) | **100 MHz** |
| `0Bh` fast read | 120 MHz | 120 MHz at 3.0-3.6 V, 108 MHz at 2.7-2.9 V |
| `BBh` dual I/O read | 120 MHz (104 MHz with 4 dummy cycles, p. 9, table 5-3-2) | same as `0Bh` |
| `EBh` quad I/O read | 120 MHz (104 MHz with 6 dummy cycles, p. 9, table 5-3-2) | same as `0Bh` |

Only the plain `03h` read is slow, and only on Puya and Winbond. The pico-sdk boot code reads with `EBh` at 75 MHz,
so the `03h` limit only matters to firmware that runs without boot stage 2.

Firmware without boot stage 2 (for example the ChibiOS-based QMK fork
[emolitor/qmk_firmware `em-rp2350`](https://github.com/emolitor/qmk_firmware/tree/em-rp2350)) keeps the read mode that
the bootrom found at boot. From the
[RP2350 bootrom source](https://github.com/raspberrypi/pico-bootrom-rp2350) (`src/main/arm/varm_flash_boot.c`,
`src/main/native/native_generic_flash.h`, `src/main/arm/arm8_bootrom_rt0.S`):

1. Flash boot tries the read modes fastest first: `EBh` quad, `BBh` dual, `0Bh` serial, then `03h` serial, all with
   QMI `CLKDIV` 3. If none of them finds a valid image, it doubles the divider (6, 12, 24) and tries again.
2. The `EBh` and `BBh` modes send the command on every read (mode byte `00h`, no continuous read).
3. The first mode that finds the image stays active when the image starts. The bootrom also stores it in boot RAM so
   it can restore it later.
4. `CLKDIV` 3 is meant for the full 150 MHz system clock: the source comment says "50 MHz at max clk_sys of 150 MHz".

What that means for V2 with such firmware:

- **QE = 0** (factory state of the W25Q64JVSSIM, Puya and Boya): the `EBh` attempt fails, and the bootrom settles on
  `BBh` dual I/O, 2 bits per clock at 50 MHz. Dual I/O works with QE = 0 (Puya V1.5 p. 4, pin description note 2;
  Boya Rev 2.9 p. 10, section 4.2 lists no QE requirement for dual, while section 4.3 requires it for quad; QE
  default 0, p. 17).
- **QE = 1**: QE is non-volatile, so it only has to be set once, by any firmware. From then on the bootrom boots
  with `EBh` quad at 50 MHz, without boot stage 2.
- **Read formats match:** the bootrom's `BBh` (command, address and mode byte at 2 bits per clock, no dummy) and `EBh`
  (address, mode byte, 4 dummy clocks) are the formats in Puya's command table (p. 22: `BBh` 4 dummy clocks, `EBh` 6)
  and Boya's (pp. 34 and 36). Mode byte `00h` keeps both out of continuous-read mode (that needs M5-4 = 10).
- `03h` is only a fallback. At 50 MHz it stays under Puya's 55 MHz and well under Boya's 100 MHz; Winbond's 50 MHz is
  right at the limit.
- The ChibiOS flash driver restores the saved read registers after each EEPROM write. That works because these
  bootrom modes send the command on every read.

### Estimated read speed

Added 13 Nov 2026. These are clock-count estimates, not measurements: command, address, mode/dummy and data clocks
per 8-byte XIP cache-line fill. Chip-select gaps and synchroniser delays are left out, so real figures are a little
lower.

- **RP2350 (V2, firmware without boot stage 2):** 150 MHz / `CLKDIV` 3 = 50 MHz SCK. The bootrom sets `COOLDOWN` = 1,
  so sequential line fills continue without resending the command and address.
- **RP2040 (Rev 3):** Leyden Jar's firmware uses QMK's precompiled W25Q080 boot stage 2, which sets the SSI `BAUDR`
  to 4 (pico-sdk default: 2). At 125 MHz system clock that is 31.25 MHz SCK, with `EBh` quad in continuous-read mode
  (no command byte after the first read), but the address is sent again on every miss.

| Mode | Cmd | Addr | Mode + dummy | Data | Clocks per miss | Time per miss | ≈ CPU cycles |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| RP2350 `BBh` dual, 50 MHz | 8 | 12 | 4 | 32 | 56 | 1.12 µs | 170 |
| RP2350 `EBh` quad, 50 MHz | 8 | 6 | 2 + 4 | 16 | 36 | 0.72 µs | 108 |
| RP2350 `03h` serial, 50 MHz (fallback) | 8 | 24 | — | 64 | 96 | 1.92 µs | 288 |
| Rev 3 RP2040 `EBh` quad, 31.25 MHz | — | 6 | 2 + 4 | 16 | 28 | 0.90 µs | 112 |

| Mode | Random misses | Sequential | Interface limit |
| --- | ---: | ---: | ---: |
| RP2350 `BBh` dual, 50 MHz | ~7 MB/s | ~12.5 MB/s | 12.5 MB/s |
| RP2350 `EBh` quad, 50 MHz | ~11 MB/s | ~25 MB/s | 25 MB/s |
| Rev 3 RP2040 `EBh` quad, 31.25 MHz | ~9 MB/s | ~9 MB/s (no chaining) | 15.6 MB/s |

- V2 in dual mode (QE = 0) is about 20% slower than Rev 3 per random miss and faster on sequential reads. Both chips
  have a 16 KB XIP cache, so a keyboard firmware loop runs mostly from cache either way.
- Rev 3's quad mode is held back by QMK's conservative `BAUDR` 4, so it is only a little faster than V2's dual mode.
- Setting QE once on V2 gives `EBh` quad at 50 MHz, faster than Rev 3 on every access pattern, with no boot stage 2.
- The RP2350 rows apply to Winbond, Puya and Boya alike: the command formats are the same, so the clock counts are
  too. The chips differ only in margin: at 50 MHz Boya uses half its `03h` limit, Puya 91% and Winbond all of it.
  A `CLKDIV` of 2 (75 MHz) would still be within Puya's and Boya's dual and quad limits.

## 8 MB parts you can buy

The cheapest 8 MB option that works with the default boot code is the Puya P25Q64SH at $0.76, in SOP-8. Every
compatible 8 MB part in a 4x4 mm package costs $2.23 or more. Prices are for 1 piece, read on 28 Oct 2026.

| Part | Package | Default boot code? | Where | Price (USD) | Stock |
| --- | --- | --- | --- | ---: | ---: |
| [P25Q64SH-SSH-IT](https://jlcpcb.com/partdetail/C5263845) (Puya) | SOP-8 150 mil | yes | JLCPCB C5263845 | 0.76 | 11,850 |
| [P25Q64SH-SSH-IR](https://jlcpcb.com/partdetail/C18185312) (Puya) | SOP-8 150 mil | yes | JLCPCB C18185312 | 0.78 | 5,331 |
| [BY25Q64ESSIG(R)](https://jlcpcb.com/partdetail/C22471254) (Boya) | SOP-8 208 mil | yes | JLCPCB C22471254 | 0.87 | 3,450 |
| [FM25Q64AI3-SOB-T-G](https://jlcpcb.com/partdetail/C19626526) (Fudan) | SOP-8 208 mil | yes | JLCPCB C19626526 | 1.04 | 11,766 |
| [W25Q64JVSSIM](https://jlcpcb.com/partdetail/C5362615) (Winbond, current U1) | SOIC-8 208 mil | yes | JLCPCB C5362615 | 2.97 | 9,073 |
| [W25Q64JVZEIQ](https://jlcpcb.com/partdetail/C571262) (Winbond) | WSON-8 6x8 | yes | JLCPCB C571262 | 3.66 | 6,700 |
| [W25Q64JVXGIQ](https://www.digikey.com/en/products/detail/winbond-electronics/W25Q64JVXGIQ-TR/15181863) (Winbond) | XSON-8 4x4 | yes | DigiKey | 4.53 | 35,041, supply constrained |
| [W25Q64JVXGIM](https://jlcpcb.com/partdetail/C6604688) (Winbond, U1 until 31 Oct 2026) | XSON-8 4x4 | yes | JLCPCB C6604688 | 7.16 | 4,876 |
| [GD25Q64ESIGR](https://jlcpcb.com/partdetail/C2831359) (GigaDevice) | SOP-8 208 mil | no | JLCPCB C2831359 | 1.00 | 17,512 |
| [GD25Q64ETIGR](https://jlcpcb.com/partdetail/C2976334) (GigaDevice) | SOP-8 150 mil | no | JLCPCB C2976334 | 1.30 | 9,305 |
| [GD25Q64EQIGR](https://www.digikey.com/en/products/detail/gigadevice-electronics-singapore-pte-ltd/GD25Q64EQIGR/20531989) (GigaDevice) | USON-8 4x4 | no | DigiKey | 2.23 | 5,774, purchase limit |
| [ZD25Q64DSIGT](https://jlcpcb.com/partdetail/Zetta-ZD25Q64DSIGT/C55199021) (Zetta) | SOP-8 208 mil | no | JLCPCB C55199021 | not shown | not shown |

The Zetta ZD25Q64DSIGT is the part the original Rev 4 plan named. It was checked on 4 Nov 2026: its pinout and
208 mil outline (body 5.17 x 5.22 mm, 7.70-8.10 mm across the leads, datasheet p. 84) match the W25Q64JVSSIM, so it
fits U1's footprint unchanged. Only the boot code differs. The JLCPCB page (extended part) showed no price or stock.

Puya's datasheet also lists the P25Q64SH in USON 4x4 and 3x2 mm, but no distributor I checked stocks those versions.

## U1 options on the V2 footprint (208 mil)

Added 12 Nov 2026. U1 on Leyden Jar V2 uses `Leyden_Jar:SOIC-8_5.3x5.3mm_P1.27mm` (208 mil). These 8 MB parts fit
it with no board change and work with the default boot code, so only U1's Value, LCSC and Datasheet fields change.
The board's end user plans to fit the Puya P25Q64SH-SUH. Prices are for 1 piece at JLCPCB (all extended parts), read
on 12 Nov 2026.

| Part | Package | JLCPCB # | Price (USD) | Stock | Notes |
| --- | --- | --- | ---: | ---: | --- |
| [P25Q64SH-SUH-IT](https://jlcpcb.com/partdetail/C5691158) (Puya) | SOP-8 208 mil | C5691158 | 0.64 | 104 | End user's choice. Tube (reel of 96). Low stock: enough for a small batch only |
| [P25Q64SH-SUH-IR](https://jlcpcb.com/partdetail/C5274904) (Puya) | SOP-8 208 mil | C5274904 | 0.81 | 0 | Same chip on tape and reel; out of stock |
| [BY25Q64ESSIG(R)](https://jlcpcb.com/partdetail/C22471254) (Boya) | SOP-8 208 mil | C22471254 | 0.89 | 2,981 | Tape and reel. JLCPCB labels the package "SSOP-8-208mil" |
| [BY25Q64ESSIG(T)](https://jlcpcb.com/partdetail/C50172598) (Boya) | SOP-8 208 mil | C50172598 | 0.86 | 116 | Tube |
| [W25Q64JVSSIM](https://jlcpcb.com/partdetail/C5362615) (Winbond, current U1) | SOIC-8 208 mil | C5362615 | 2.78 | 5,740 | QE off from the factory, set by the boot code |
| [W25Q64JVSSIQ](https://jlcpcb.com/partdetail/C2904572) (Winbond) | SOIC-8 208 mil | C2904572 | 2.15 | 1 | Effectively out of stock. C179171 (same part) is pre-order only: 2 in stock, about $1.91, minimum 5 |

- **Puya P25Q64SH-SUH fits U1 unchanged:** datasheet V1.5 p. 98 gives 7.80-8.00 mm across the leads (E), body
  5.28 x 5.23 mm, 1.27 mm pitch, the same as the W25Q64JVSSIM; the pinout (p. 4) is the standard 25-series one. In
  the suffix, I = -40 to 85 °C, T = tube, R = tape and reel (p. 95), so -IT and -IR are the same chip.
- **Fallbacks:** Boya BY25Q64ESSIG(R) is the in-stock low-cost drop-in, Winbond W25Q64JVSSIM the proven one.
- The 150 mil P25Q64SH-SSH-IT/-IR in the 8 MB table above do **not** fit U1's 208 mil pads.

## Prototype tests

Added 12 Nov 2026. The first V2 prototypes get one board per 208 mil part (Winbond, Puya, Boya). Each board is tested
on its own, not plugged into the keyboard PCB, to check that it runs and reboots as it should. Upstream QMK doesn't
support the RP2350 yet, so a small pico-sdk test program, built with the default boot code (`boot2_w25q080`), is the
quickest way to run these tests.

Before U1 is fitted:

1. Measure the rails: +5V, 3V3 and +1V1. +1V1 comes from the external LDO and must be within the DVDD range,
   1.05-1.16 V.
2. Plug in USB. With no flash, the RP2350 has nothing to boot and should come up as the BOOTSEL USB drive. That
   proves the MCU, crystal, core supply and USB path before the flash is involved.

After U1 is fitted:

1. Read the JEDEC ID with `9Fh` (pico-sdk `flash_do_cmd`) to confirm the board talks to the chip and which chip it
   has. Expected: Winbond `EF 70 17` for the W25Q64JV-IM/-JM (`EF 40 17` is the -IQ/-JQ; corrected 6 Dec 2026 after
   the prototype read `EF 70 17`), Puya `85 60 17` (datasheet V1.5, ID table), Boya `68 40 17` (Rev 2.9, p. 20, Table 8).
2. Read status register 2 with `35h` after boot and check that QE (bit 1) is set: the boot code enabled quad mode,
   not just plain serial mode. The default boot code expects SR2 to read exactly `02h`; any other value makes it
   rewrite the status registers on every boot.
3. Check every reset path:
   - RUN button while the board stays powered: the continuous-read reset check above, the one that matters most
     for the non-Winbond chips.
   - Full power cycle.
   - Watchdog reset from firmware.
   - `picotool reboot -u` into BOOTSEL, then back to the application.
   - BOOT button held during reset.
4. Erase and program a sector from firmware, then read it back. Vial/QMK keep their EEPROM data in flash, so the
   write path must work, not only reads.
5. Added 13 Nov 2026, for firmware without boot stage 2 (QMK/ChibiOS): read `QMI->M0_TIMING`, `M0_RCMD` and
   `M0_RFMT` at runtime. Expected: `CLKDIV` (bits 7:0 of `M0_TIMING`) = 3, and the read command (bits 7:0 of
   `M0_RCMD`) `BBh` while QE = 0, `EBh` once QE = 1. See "Read clock limits and the bootrom's own read mode" above.

## Prototype test results

Added 6 Dec 2026. One V2 prototype per part, U1 hand-soldered, each board on its own (USB only, no keyboard), at room
temperature. All three parts pass every test below.

**Test firmware.** Instead of the pico-sdk program planned above, the tests ran on the platform the V2 keyboard
firmware actually uses: the ChibiOS-based QMK of the Vial fork (branch `leyden_jar_v2`, target
`leyden_jar/v2_flashtest`). It has no boot stage 2, so XIP runs in the read mode the bootrom picked, and EEPROM data
goes through QMK's wear-leveling driver and the ChibiOS flash driver, as in the keyboard. Results go to the QMK console.
At each boot the firmware:

- records the reset reason (POWMAN `CHIP_RESET`, `WATCHDOG_REASON`) and the QMI `M0` read registers the bootrom left;
- sends `9Fh`, `05h`, `35h`, `15h`, `4Bh` and `5Ah` (SFDP) from RAM through QMI direct mode, with XIP off;
- counts boots in the wear-leveling EEPROM and reads the count back;
- checks that the 4 KB sector at 4 MB still holds the pattern the previous boot wrote, then erases it, checks it is
  blank, programs a new pseudo-random pattern and reads it back through both the cached and the uncached XIP windows;
- on command, resets the chip in different ways and sets or clears QE (SR2 bit 1, non-volatile).

The pico-sdk path (`boot2_w25q080`, continuous read, scenario 2 above) was **not** tested: it only matters for
firmware built with the pico-sdk, not for the QMK keyboard firmware.

| | Winbond W25Q64JVSSIM | Boya BY25Q64ESSIG | Puya P25Q64SH-SUH |
| --- | --- | --- | --- |
| JEDEC ID (`9Fh`) | `EF 70 17` | `68 40 17` | `85 60 17` |
| SR1 / SR2 / SR3 as delivered | `00` / `00` / `60` | `00` / `00` / `40` | `00` / `00` / `20` |
| SFDP | rev 1.5, 16-dword basic table | rev 1.0, 9-dword basic table | rev 1.0, 9-dword basic table |
| Unique ID (`4Bh`) | 8 bytes, then repeats | 16 bytes | 16 bytes |
| Bootrom read mode, QE = 0 | `BBh` dual I/O, `CLKDIV` 3 | same | same |
| Bootrom read mode, QE = 1 | `EBh` quad I/O, `CLKDIV` 3 | same | same |
| QE set and clear | `31h` (SR2 alone), first try | same | same |
| 4 KB erase / program | 52-57 ms / 14-16 ms | 28-30 ms / 14-17 ms | 17-18 ms / 32-34 ms |
| Pattern kept across every reset | yes, 0 bytes differ | yes | yes |
| EEPROM boot counter | correct, 23 boots | correct, 12 boots | correct, 12 boots |

**Read mode.** The QMI registers are the same on all three parts and match "Read clock limits and the bootrom's own
read mode" above. With QE = 0: `M0_TIMING` `60007203`, `M0_RFMT` `00009154`, `M0_RCMD` `000000BB` (`BBh`, address,
mode byte and data 2 bits per clock, mode byte `00h`, no dummy cycles). After QE was set and the chip reset:
`M0_RFMT` `000492A8`, `M0_RCMD` `000000EB` (`EBh`, quad address, mode byte and data, 4 dummy clocks). In both modes
`CLKDIV` is 3, 50 MHz at the 150 MHz system clock. The sector test passed in quad mode too.

**Reset paths.** Each one followed by a full report (reset reason, counter + 1, pattern kept, sector test passed):

| Reset | Winbond | Boya | Puya |
| --- | --- | --- | --- |
| Power-up (USB plugged in) | yes | yes | yes |
| RUN pads shorted while powered | yes | yes | yes |
| Watchdog, triggered directly (`PSM WDSEL` + `WATCHDOG CTRL TRIGGER`) | yes | yes | yes |
| Bootrom reboot API, normal boot (`rpRomReboot`) | yes | yes | yes |
| `NVIC_SystemReset()` (QMK's soft reset) | yes | yes | yes |
| Jump to BOOTSEL from firmware (QMK `bootloader_jump`, `QK_BOOT`) | yes | yes | yes |
| BOOT pads shorted while plugging in | yes | yes | yes |
| Bootrom reboot into the application after a UF2 copy | yes | yes | yes |

**Erase and program times** include driver overhead (XIP off and on for every page, 1 ms timer resolution), so they
compare the parts but aren't datasheet figures. The Puya erases fastest and programs slowest. Neither matters on a
keyboard: reads are what the firmware does all the time, and all three read at the same bootrom-set 50 MHz. Writes only
happen when Vial saves a setting (a few bytes) or a UF2 is flashed (about 1 s for a 70 KB image on any of the three).
The Boya's first erase, of a sector that was still blank from the factory, took 1 ms: it seems to skip erasing a blank
sector.

**Notes for firmware:**

- QE is non-volatile and `31h` writes it on all three parts, so QMK firmware could set it once to move the bootrom from
  `BBh` dual to `EBh` quad. The `01h` + 2 bytes fallback was never needed.
- Clearing QE while XIP runs `EBh` stops XIP at once: the next code fetch fails and the CPU crashes. Firmware that
  changes QE in that state must reset the chip from code running in RAM (the test firmware does this now). Setting
  QE while XIP runs `BBh` is harmless, since dual I/O works with either QE value.
- QMK Toolbox doesn't reconnect to the HID console after a fast warm reset (the board is off USB for under a second),
  so a board that rebooted fine can look hung. `qmk console` reconnects by itself.

**Conclusion:** with the V2 QMK firmware, the Winbond, Boya and Puya 208 mil parts all work as U1 and behave the
same apart from erase/program timing. The choice between them is price and stock (see "U1 options on the V2 footprint
(208 mil)" above). Not covered: the pico-sdk boot2 path, temperature, and more than one sample per part.

## 4 MB parts you can buy

At 4 MB the cheapest part that works with the default boot code is the Boya BY25Q32ESTIG at $0.42 in SOP-8 150 mil.
The smallest is the Pico 2's own Winbond W25Q32RVXHJQ, XSON 2x3 mm at $3.90. Prices are for 1 piece at JLCPCB, read on
28 Oct 2026; all parts are 3.3 V.

| Part | Package | Default boot code? | JLCPCB # | Price (USD) | Stock |
| --- | --- | --- | --- | ---: | ---: |
| [BY25Q32ESTIG](https://jlcpcb.com/partdetail/C22391875) (Boya) | SOP-8 150 mil | yes | C22391875 | 0.42 | 1,341 |
| [BY25Q32ESTIG(R)](https://jlcpcb.com/partdetail/C53426826) (Boya) | SOP-8 150 mil | yes | C53426826 | 0.57 | 417 |
| [BY25Q32ESSIG](https://jlcpcb.com/partdetail/C22391874) (Boya) | SOP-8 208 mil | yes | C22391874 | 0.66 | 5,899 |
| [W25Q32JVZPIQ](https://jlcpcb.com/partdetail/C571260) (Winbond) | WSON-8 5x6 | yes | C571260 | 1.43 | 8,182 |
| [W25Q32JVSSIQ](https://jlcpcb.com/partdetail/C179173) (Winbond) | SOIC-8 208 mil | yes | C179173 | 1.48 | 3,178 |
| [W25Q32JVSNIQ](https://jlcpcb.com/partdetail/C5355146) (Winbond) | SOIC-8 150 mil | yes | C5355146 | 1.55 | 14,533 |
| [W25Q32RVCSJQ](https://jlcpcb.com/partdetail/C54442318) (Winbond) | SOP-8 208 mil | yes | C54442318 | 1.81 | 403 |
| [W25Q32RVSNJQ](https://jlcpcb.com/partdetail/C35516971) (Winbond) | SOIC-8 150 mil | yes | C35516971 | 2.12 | 2,000 |
| [W25Q32JVUUIQ](https://jlcpcb.com/partdetail/C2999380) (Winbond) | USON-8 3x4 | yes | C2999380 | 2.52 | 2,207 |
| [W25Q32RVXHJQ](https://jlcpcb.com/partdetail/C32246052) (Winbond, used on Pico 2) | XSON-8 2x3 | yes | C32246052 | 3.90 | 1,563 |
| [W25Q32JVXGIQ](https://jlcpcb.com/partdetail/C2456238) (Winbond) | XSON-8 4x4 | yes | C2456238 | 8.88 | 66 |
| [P25Q32SH-SSH-IT](https://jlcpcb.com/partdetail/C2833294) (Puya) | SOP-8 150 mil | unclear | C2833294 | 0.74 | 6,626 |
| [GD25Q32ESIGR](https://jlcpcb.com/partdetail/C2832998) (GigaDevice) | SOP-8 208 mil | likely no | C2832998 | 0.84 | 20,550 |
| [GD25Q32ETIGR](https://jlcpcb.com/partdetail/C2986328) (GigaDevice) | SOP-8 150 mil | likely no | C2986328 | 1.04 | 10,917 |
| [GD25Q32EWIGR](https://jlcpcb.com/partdetail/C2928892) (GigaDevice) | WSON-8 5x6 | likely no | C2928892 | 1.12 | 1,294 |
| [GD25Q32EEIGR](https://jlcpcb.com/partdetail/C2973794) (GigaDevice) | USON-8 2x3 | likely no | C2973794 | 1.23 | 6,720 |

- **Boya BY25Q32ES:** its [datasheet](https://cdn.sparkfun.com/assets/2/0/b/3/1/2024-ESP-01S_Flash-BY25Q32ES.pdf)
  (p. 30) says 01h followed by 2 bytes writes status registers 1 and 2, like Winbond.
- **Puya P25Q32SH is unclear:** Puya's
  [migration note P25Q32H to P25Q32SH](https://www.lcsc.com/datasheet/C2833294.pdf) (p. 5) lists 01h with only 1 data
  byte and QE in SR2, written by 31h. Unlike the 8 MB P25Q64SH, that points to the AT25SF128A-style boot code; check
  the full datasheet before using it.
- **GigaDevice GD25Q32E:** the 32 Mbit datasheet was not checked. It is the same E generation as the GD25Q64E, so expect
  the same 31h requirement.
- **Winbond W25Q32RV** is the exact chip on Raspberry Pi's Pico 2, so it is the most proven 4 MB option. Its XSON 2x3
  size matches the 2x3 mm class of Rev 3's W25Q16JVUXIQ; compare the land patterns before reusing that footprint.

## Sources

- Raspberry Pi, [Hardware design with RP2350](https://pip-assets.raspberrypi.com/categories/1214-rp2350/documents/RP-008280-DS-2-hardware-design-with-rp2350.pdf), sections 3.1 and 3.3
- Raspberry Pi, [Pico 2 datasheet](https://datasheets.raspberrypi.com/pico/pico-2-datasheet.pdf)
- Raspberry Pi, [pico-sdk RP2350 boot stage 2 sources](https://github.com/raspberrypi/pico-sdk/tree/master/src/rp2350/boot_stage2)
- GigaDevice, [GD25Q64E datasheet Rev 1.4](https://www.gigadevice.com.cn/Public/Uploads/uploadfile/files/20220714/DS-00484-GD25Q64E-Rev1.4.pdf)
- Puya, [P25Q64SH datasheet V1.5](https://www.puyasemi.com/download_path/%E6%95%B0%E6%8D%AE%E6%89%8B%E5%86%8C/Flash%20%E8%8A%AF%E7%89%87/P25Q64SH_Datasheet_V1.5.pdf)
- Boya, [BY25Q64ES datasheet Rev 2.9](https://dfsimg1.hqewimg.com/group6/M00/06/85/wKhk6WpQPxKAblswAEnnmtKnVYs835.pdf)
- Boya, [BY25Q32ES datasheet](https://cdn.sparkfun.com/assets/2/0/b/3/1/2024-ESP-01S_Flash-BY25Q32ES.pdf)
- Puya, [Migration from P25Q32H to P25Q32SH application note](https://www.lcsc.com/datasheet/C2833294.pdf)
- Fudan, [FM25Q64 datasheet Ver 1.0](https://mt-system.ru/upload/8.pdf)
- Zetta, [ZD25Q64D datasheet (LCSC C55199021)](https://datasheet.lcsc.com/datasheet/pdf/cc7cb1d7611dcd5a83b8f58cf15444c9.pdf?productCode=C55199021)
- QMK, [issue #25881: RP2350 support](https://github.com/qmk/qmk_firmware/issues/25881)
- Prices and stock: [JLCPCB parts library](https://jlcpcb.com/parts), [LCSC](https://www.lcsc.com/search?q=P25Q64SH),
  DigiKey pages linked in the table, read on 28 Oct 2026 (208 mil U1 table: JLCPCB, 12 Nov 2026)
