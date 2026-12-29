# 1.7 GHz Meteor HRPT antenna

![The antenna with chicken wire on it](images/antenna.jpg)

This is a helicone (a helix antenna sitting in a cone) for downloading full resolution weather pictures straight from the Meteor-M satellites at 1.7 GHz. You 3D print the frame and make the rest from stuff around the house. The only part of the antenna you should have to buy is the coax connector.

It's the 1.7 GHz antenna from my [RadAround paper](https://arxiv.org/abs/2511.11392). In the test chamber it got 14 dBi with a beam about 40° wide, so you can point it by hand. That was with fine steel mesh. Chicken wire has bigger holes, so expect a bit less.

**Only have an RTL-SDR and the dipole it came with?** Start with [this page](DIPOLE.md) instead. It gets you Meteor pictures on 137 MHz without building anything.

Files: [STLs for printing](stl) and the CAD, [1.7ghz Antenna.step](1.7ghz%20Antenna.step)

I also put my [2.4 GHz antenna](2.4ghz) in here. It's a separate antenna and isn't for Meteor.

## What you need

**For the antenna**

| Part | Where to get it |
|---|---|
| Helix wire, about 1.3 m (4.5 ft) | Thick craft copper wire or solid electrical wire, 10 to 14 AWG. It has to fit through a 4 mm hole |
| Cone | Chicken wire, about 55 x 55 cm. Smaller holes are better, 1/2 inch or less if you have it |
| Bottom reflector | Scrap sheet metal: old PC case, baking tray, anything flat you can solder or bolt to |
| Bolts | 2 M8 bolts with nuts for the helix, 4 or more small bolts (M3 or so) with washers for grounding |
| Frame | 3D printed, plus small screws (about 2 mm) or glue |
| **Coax connector** | **Buy this one.** SMA female panel mount, plus a short SMA cable |

Tools: drill, tin snips, soldering iron, sandpaper, multimeter.

**For the radio**

You also need an SDR, a laptop and an LNA (amplifier) with a 1.7 GHz filter. Don't skip the LNA, the signal is really weak. I used the [Nooelec SAWbird+ GOES](https://www.nooelec.com/store/sawbird-plus-goes.html), about $45.

## Can an RTL-SDR do 1.7 GHz?

Yes. The normal RTL-SDR (R820T2/R860 tuner) [goes up to 1766 MHz](https://www.rtl-sdr.com/about-rtl-sdr/) and Meteor is at 1700 MHz. A V3 is about $35 to $40.

It's close to the limit though. The signal is about 2.6 MHz wide and an RTL-SDR is only stable up to about 2.56 MSPS, so you just barely fit it. [People do decode Meteor HRPT this way](https://sgcderek.github.io/blog/beginner-hrpt-guide.html), so if you already have one, use it.

If you want more room, the next cheapest I'd get is the [Airspy Mini](https://airspy.com/airspy-mini/), about $100. It does 3 and 6 MSPS so the whole signal fits. It can only send 50 mA up the coax and the SAWbird+ needs 180 mA, so power the LNA from its own micro USB port.

## Build it

### 1. Print the frame

Print these from the [stl](stl) folder. They're already the right size and laid flat, and they all fit on a 220 mm bed.

- 1 [base.stl](stl/base.stl)
- 1 [helix_support.stl](stl/helix_support.stl)
- 8 [spoke_x8.stl](stl/spoke_x8.stl)
- 8 [outer_ring_x8.stl](stl/outer_ring_x8.stl)

I used PETG.

If you use the STEP file instead, **scale it to 10%**, it comes in 10 times too big. When it's right, the base is 150 mm across and the helix support is 170 mm tall.

### 2. Make the bottom reflector

1. Cut a 133 mm (5 1/4 inch) circle out of the scrap metal. Wear gloves and file the edge.
2. Sand off any paint. Everything that touches this plate needs bare metal.
3. Drop it in the base and use the two big holes in the base as a guide to drill 9 mm holes through it.
4. Stack it: base on the bottom, metal plate, then the helix support on top. Put the 2 M8 bolts through.

### 3. Drill the coax hole

![Red pin shows where the coax comes through](images/coax-hole.jpg)

The red pin is where the coax comes through. It's 28 mm from the center, about 20 mm before the lowest wire hole, on the solid side of the helix support.

1. Take the helix support back off and drill a 5 mm hole in its foot at that spot. Drill from underneath, the posts are in the way from the top.
2. Put it back on, stick a marker through the hole to mark the metal plate, then drill the plate there. Make the hole just big enough for the connector's white insulator, around 5 mm for most SMA. **The center pin can't touch the plate.**
3. Cut away the plastic base behind that hole so the connector body sits flat on the bare metal.
4. Bolt the connector to the back of the plate. That's your ground, so make it tight.
5. Bolt the helix support back on.

### 4. Wind the helix

1. Strip the wire if it's insulated. Craft wire usually has a clear coating, so sand the end you're going to solder.
2. Wrap it around something about 50 mm (2 inches) wide to get the curve.
3. Start at the top and screw it down through the holes like a corkscrew until it comes out of the lowest one. It should go the same way as a normal screw thread. The holes only let it go that way, and Meteor needs it (right hand polarization).
4. Solder the bottom end to the connector's center pin. Keep that first bit low and close to the plate without touching it.
5. Cut the top end off just past the last hole. It doesn't connect to anything.

You should have about 6.5 turns, 56 mm across, 24.7 mm apart.

### 5. Put on the chicken wire

1. Screw or glue the 8 spokes to the base and the 8 ring pieces to the spokes.
2. Cut a chicken wire circle about 54 cm across. Cut a 10 cm hole in the middle and a slice out of the side, about 1/7 of the circle.
3. Pull it into a cone, lay it inside the frame and twist the seam together. Zip tie it to the spokes.
4. Snip the inside edge into tabs and fold them down onto the metal plate.
5. Bolt the tabs to the plate with washers in at least 4 spots, spread around the circle. This grounds the cone to the reflector. Keep the tabs away from the helix.

### 6. Check it with a multimeter

- Connector body to metal plate: beeps
- Connector body to chicken wire: beeps, check all the way around
- Center pin to helix wire: beeps
- Center pin to metal plate: **no beep**

If one is wrong, fix it now. It's usually paint under a bolt.

## Get a picture

You need:
- [SDR++](https://www.sdrpp.org/) to look at the signal
- [SatDump](https://www.satdump.org/) to decode it ([GitHub](https://github.com/SatDump/SatDump/releases))
- [N2YO](https://www.n2yo.com/) to track the satellites

Then:

1. **Find a pass.** Look up [Meteor M2-3](https://www.n2yo.com/passes/?s=57166) or [Meteor M2-4](https://www.n2yo.com/passes/?s=59051) on N2YO and set your location. Pick one that goes above 40° or so. Check [this status page](https://usradioguy.com/meteor-satellite/) too, sometimes they turn the transmitter off.
2. **Hook it up.** Antenna, then LNA, then coax, then SDR. Put the LNA right at the antenna, not at the laptop end.
3. **Test it in SDR++.** Tune to 1700 MHz and turn on the bias tee if that's what powers your LNA. The noise should jump up when the LNA turns on. Close SDR++ after, only one program can use the SDR at a time.
4. **Set up SatDump.** Open the Recorder tab, pick your SDR and set it to 1700 MHz. Use 2.56 MSPS for RTL-SDR (2.4 if it drops samples) or 3 MSPS for the Airspy Mini. Under Processing pick `METEOR HRPT`, choose an output folder and hit start when the pass starts.
5. **Point it.** Go outside with a clear view of the sky, aim the open end of the cone at the satellite and follow it using N2YO. Move slowly and watch the SNR number in SatDump. Keep it as high as you can.
6. **Stop when it's gone.** Hit stop and SatDump makes the pictures and puts them in your output folder.

**Not working?**
- No signal at all: check the LNA has power, then do the multimeter check again.
- You see the signal but it won't decode: get closer to pointing right at it, try a higher pass, and turn the SDR gain up or down a bit.

## Credit and license

The antenna is based on the [1.7 GHz HRPT Helicone Antenna by t0nito](https://www.thingiverse.com/thing:6436342), shared under Creative Commons Attribution-ShareAlike. I took out the extra structure around the reflector to make it lighter and simpler. This version is shared under the same license, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

If you use it for research, the paper is [RadAround: A Field-Expedient Direction Finder for Contested IoT Sensing & EM Situational Awareness](https://arxiv.org/abs/2511.11392) (Maute, Roberts, Peköz, IEEE MILCOM 2025).
