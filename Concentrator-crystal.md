### Description
This scripted entity is designed to sum a bunch of laser beam parameters. Every time a beam hits, its source will be added to the crystal sources for the output superposition beam to be calculated.

[!][crystal](https://raw.githubusercontent.com/dvdvideo1234/LaserSTool/main/data/laseremitter/tools/pictures/crystal.jpg)

### Calculating beam parameters
The beam behavior and visuals ( texture, sounds, color, flags etc. ) will be taken from the entity that is considered as dominant producing the most powerful beam that hits the crystal. The beam power is calculated using the formula `p = 3 * w + d`, where `p` is the power being considered, `w` is current beam width and `d` is the damage. You can easily create crystal loops that will stay sustained until something blocks the beam path or a given refraction material absorbs some of the power when passing trough it.