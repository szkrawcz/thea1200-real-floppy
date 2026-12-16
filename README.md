# THEA1200 — Real Floppy Drive (Greaseweazle)

Boot **real physical Amiga floppy disks** on Retro Games' **THEA1200**, straight from the
machine's menu — no firmware hacking required.

THEA1200 runs **amiberry 5.8.1**, which already includes FloppyBridge. These configs just
switch **DF0** over to a physical drive via a **Greaseweazle** interface, so a real disk in
a real drive boots like it would on an actual Amiga.

## What you need

- A **Greaseweazle** interface (tested with V4.1)
- A **real 3.5" floppy drive** + the right ribbon/power
- **Correctly written Amiga floppies** (bootable)
- A FAT32 USB stick for THEA1200

## Install

Copy the `Real Floppy` folder onto your THEA1200 USB stick (into your games/USB area).
Two menu entries appear:

- **Real Floppy A500 KS1.3** — Kickstart 1.3 (`kick34005`)
- **Real Floppy A500 KS2.04** — Kickstart 2.04 (`kick37175`)

Plug in the Greaseweazle + drive, insert a bootable disk, pick an entry — it boots from the
physical drive. Press **F10** to open the amiberry GUI if you want to tweak anything.

## How it works

Each menu entry is a **blank/dummy `.adf`** (so it shows up in the menu) plus a same-named
**`.cfg`** that reconfigures the machine. The key lines that turn DF0 into a physical
Greaseweazle drive:

```
floppy0type=8                      ; FloppyBridge drive type
floppy0subtype=0
floppy0subtypeid=1:Normal          ; FloppyBridge "Normal" profile
amiberry.drawbridge_driver=1       ; 1 = Greaseweazle (DrawBridge driver family)
amiberry.drawbridge_serial_autodetect=true
amiberry.drawbridge_detect=probe
```

Kickstart is selected explicitly with `kickstart_rom_file=`, and the A500 hardware (OCS,
512K chip + 512K slow) via `manhattan.amiga_model=A500R130`.

## Notes

- **Read-only.** The physical drive is mounted read-only — great for loading/booting, but
  games that save back to disk won't write.
- **Power.** I used a **Raspberry Pi 5 power supply** for the drive — give it proper, stable
  power, don't starve it off the Greaseweazle alone.
- **Pin-34 / drive-select cable.** Mind whether your drive is seen as **A** or **B** — the
  cable (pin 34 / the twist) decides this, and it matters.
- Runs on **amiberry 5.8.1** inside THEA1200.

## Credits

- **FloppyBridge** and the DrawBridge/Greaseweazle drivers by **RobSmithDev**
- **Greaseweazle** by **Keir Fraser**
- Retro Games Ltd. for **THEA1200**

Greetings from Poland! 🇵🇱
