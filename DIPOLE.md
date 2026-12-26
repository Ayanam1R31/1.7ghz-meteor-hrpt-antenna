# Meteor pictures with just the RTL-SDR dipole

If you bought the RTL-SDR kit with the dipole antenna, you can get Meteor pictures with what's in the box. No 3D printing, no LNA, no aiming.

It's a different signal than the one on the [main page](README.md) though. The same satellites send their pictures down twice:

| | LRPT (this page) | HRPT (main page) |
|---|---|---|
| Frequency | 137.9 MHz | 1700 MHz |
| Antenna | The dipole from the kit | The helicone |
| LNA | Not needed | Needed |
| Aiming | None, just leave it there | Follow the satellite by hand |
| Picture | 1 km per pixel, 3 channels, JPEG compressed | 1 km per pixel, all 6 channels, not compressed |

**Can the dipole do 1.7 GHz HRPT?** No. It picks up roughly 30 times less signal than the helicone, so it won't decode.

## What you need

- RTL-SDR with the [dipole kit](https://www.rtl-sdr.com/using-our-new-dipole-antenna-kit/)
- Laptop
- [SDR++](https://www.sdrpp.org/) to look at the signal
- [SatDump](https://www.satdump.org/) to decode it ([GitHub](https://github.com/SatDump/SatDump/releases))
- [N2YO](https://www.n2yo.com/) to see when the satellites come over

## Set up the dipole

1. Screw the two **long** telescopic elements into the dipole base.
2. Pull each one out to about **53 cm (21 inches)**. Make them the same length.
3. Open them into a V, about **120°** between them.
4. Lay the V flat, so both elements are level with the ground. Don't stand it up vertical.
5. Point the V **north or south**.
6. Put it outside on the little tripod with as much open sky as you can get. Keep it away from metal, walls and your laptop. Use the extension coax from the kit.

```
        N

  \           /
   \         /
    \       /     53 cm each side
     \     /      120 degrees between them
      \   /       flat, seen from above
       \ /
      coax
```

## Get a picture

1. **Find a pass.** Look up [Meteor M2-3](https://www.n2yo.com/passes/?s=57166) or [Meteor M2-4](https://www.n2yo.com/passes/?s=59051) on N2YO and set your location. Pick one that goes above 40° or so, in the daytime for the best pictures.
2. **Check the frequency.** Both are on 137.9 MHz at 72k right now. They switch to 137.1 MHz or 80k sometimes, so check [this status page](https://usradioguy.com/meteor-satellite/) first.
3. **Test it in SDR++.** Tune to 137.9 MHz during a pass. You should see a flat hump about 100 kHz wide. Close SDR++ after, only one program can use the SDR at a time.
4. **Set up SatDump.** Open the Recorder tab, pick your RTL-SDR and set it to 137.9 MHz and 1.024 MSPS. Leave the bias tee off, there's no LNA to power.
5. **Start decoding.** Under Processing pick `METEOR M2-x LRPT 72k`, choose an output folder and hit start when the pass starts.
6. **Leave it alone.** Don't move the antenna. A good pass is around 10 to 15 minutes.
7. **Stop when it's gone.** SatDump makes the pictures and puts them in your output folder.

## Not working?

- **No hump at all:** check the pass time and the frequency, and make sure you used the long elements.
- **Hump but no picture:** try the `80k` pipeline, then turn the gain up or down a bit. Too much gain is as bad as too little, especially near FM radio stations.
- **Black lines in the picture:** the signal dropped out. Get more open sky or wait for a higher pass. You can also turn on `Fill Missing Data` in SatDump.

Once this works, build the [helicone](README.md) and go for the 1.7 GHz one.
