# 2.4 GHz helicone

![2.4 GHz antenna](antenna.png)

This is the other antenna from my [RadAround paper](https://arxiv.org/abs/2511.11392). It's for 2.4 GHz stuff like WiFi. It won't work for Meteor, use the [1.7 GHz one](../README.md) for that.

**Files**

- [2.4ghz Antenna.step](2.4ghz%20Antenna.step): the frame and the coax connector, real size
- [helix_support_2.4ghz.stl](helix_support_2.4ghz.stl): the helix support, real size. It's a separate file because it's a mesh and doesn't export with the STEP

**Measured in the test chamber**

| | |
|---|---|
| Gain | 13.94 dBi at 2.45 GHz |
| Beamwidth (3 dB) | about 30° |
| Works from | 1.9 to 2.65 GHz |
| Polarization | Left hand (LHCP) |

**Size**

| | |
|---|---|
| Cone | 607 mm across |
| Helix support | 207 mm tall |
| Helix | 11.8 turns, 39 mm across, 17.1 mm apart |
| Wire holes | 3 mm |

![Side view](side.png)

The helix wire and the mesh aren't in the CAD. Wind the wire through the holes, it goes the opposite way of a normal screw thread.

The helix support comes from [dereksgc's helix scaffold script](https://github.com/sgcderek/helix-antenna-scaffold).
