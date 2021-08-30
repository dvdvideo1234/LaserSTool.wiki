### Description
This entity is designed to reflect a laser beam. Reflection and refraction are triggered on change of material boundary, so you can easily swap the materials around to produce reflective or refractive surface base on the trace hit texture.

![reflector](https://raw.githubusercontent.com/dvdvideo1234/LaserSTool/main/data/laseremitter/tools/pictures/sents/reflector.jpg)

### Turning the entity ON / OFF
This entity does not have such property. It is just a physics prop having with a reflective material on top.

### Calculating output beam
The output beam direction will be changed when the reflective or refractive material is hit. The visuals ( texture, sounds, color, flags etc. ) will be taken from the beam source entity from the current hit report. The divider can process recursively many beams at the same time. 

### Wire behavior
This entity has no wire ports.