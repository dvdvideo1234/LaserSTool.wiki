### Description
This scripted entity is designed to divide a laser beam to pass-trough and reflected.

![divider](https://raw.githubusercontent.com/dvdvideo1234/LaserSTool/main/data/laseremitter/tools/pictures/sents/divider.jpg)

### Turning the entity ON / OFF
The entity will be turned on whenever the input beam hit normal vector is in sync with the entity normal vector.

### Calculating output beam
The output beam behavior and visuals ( texture, sounds, color, flags etc. ) will be taken from the beam source entity from the current hit report. The divider can process recursively many beams at the same time.

### Wire behavior
This entity has only one input that is the normal local vector and two outputs.