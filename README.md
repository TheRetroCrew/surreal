# SURREAL

**A demo for every Apple II with 48K or more, by The Retro Crew.**

![A rainbow apple floats over a moonlit lake](pictures/climax.gif)

One floppy. One 6502 at 1 MHz. No sprites, no blitter, no palette, no mercy.

SURREAL is my tribute to Future Crew's *Unreal* (1992) and to the Apple ][+, Apple //e, and the Apple //c.
For seven and a half minutes it does things an Apple II was never meant to do: multi-track audio, textured 3D,
a flight through a valley, shapes cut out of the picture while the beam is drawing it. What moves is computed
as you watch.

| | | |
|:--:|:--:|:--:|
| ![](pictures/boot.png) | ![](pictures/title.png) | ![](pictures/plasma.png) |
| It starts like any Apple II. Briefly. | ONE FLOPPY. NO SAFETY NET. | Plasma in the colours of fire |
| ![](pictures/tunnel.png) | ![](pictures/voxel.png) | ![](pictures/fps.png) |
| A twisting tunnel | A valley at sunset | A castle by torchlight |
| ![](pictures/portal.png) | ![](pictures/lens.png) | ![](pictures/newyear.png) |
| A hole into another world | A lens that turns flowers into text | 1977-2027 |

## Watch it

[`Watch the video on youtube`](https://youtu.be/PfcWDAzCuWc)

## Run it

The disk is [`SURREAL.dsk`](SURREAL.dsk), a 140K Apple II 5 1/4" floppy disk image in DOS order. It starts by itself.

**In MAME**, with ROMs for the Apple IIe:

    mame apple2ee -sl4 mockingboard -flop1 SURREAL.dsk

`apple2`, `apple2p`, `apple2e` and `apple2c` work too; the //c has no slots, so leave out `-sl4 mockingboard`.
Other emulators should do, but we have not tried them all.

**On a real Apple II**, write the image to a 5.25" disk, for example with [ADTPro](https://adtpro.com/), put it in
drive 1 and switch on. **We have only tested in MAME.** If you try it on real hardware, please tell us what
you see, photographs welcome.

Any key skips to the next part. At the end it starts again.

| You have | You get |
|--|--|
| Apple II, II Plus, 48K | the whole show, except two parts that need 128K |
| IIe or //c with 128K | 80-column colours, double hi-res pictures, waves of text |
| a Mockingboard, any slot | three voices, echo and drums, in stereo |
| no sound card | one voice from the speaker, played by the drawing loops |
 
## How is that possible?

- **Claude** - Still took a lot of work on my part, but Claude did the heaving lifting.
- **Racing the beam.** The Apple II has no way to tell a program where the screen is being drawn. But reading
  one address returns the byte the video circuit is fetching at that moment. SURREAL hides position codes in
  screen memory that is never seen, reads them back, and then knows the place to the cycle. It switches
  display modes in the middle of a line, 60 times a second, in frames of exactly 17,030 cycles.
- **Programs that write programs.** The tunnel, the castle walls and the valley are drawn by code made for them
  when the part begins. The castle runs at 26 frames a second.
- **The speaker is the clock.** Without a sound card, every click comes from inside a drawing loop, and the
  same clicks keep the time.
- **No DOS.** Our own loader reads the disk and unpacks each part, in under 1K. The show takes 94K of the 140K.

All of it is plain 6502, no 65C02 needed.

## Hidden things

There are some. Look at the score. Press keys you should not press. Own a sector editor.

**Keep in touch!** https://github.com/TheRetroCrew/surreal

-Ross
