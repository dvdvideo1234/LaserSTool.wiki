### Description
This entity is designed to refract a laser beam. Reflection and refraction are triggered on a change of material boundary, so you can easily swap the materials around to produce a reflective or refractive surface based on the trace hit texture.

![reflector](https://raw.githubusercontent.com/dvdvideo1234/LaserSTool/main/data/laseremitter/tools/pictures/sents/refractor.jpg)

### Turning the entity ON / OFF
This entity does not have such a property. It is just a physics prop with a reflective material on top. You can modify its reflection ratio by applying a new texture, modify the internal configuration with right-click edit, or wire the `Ratio` port. When the internal values are zero, the entity uses the ratio from the material, otherwise it uses the internal value.

### Calculating output beam
The output beam direction will change when the reflective or refractive material is encountered. The visuals ( texture, sounds, color, flags, etc. ) will be taken from the beam source entity in the current hit report. The direction of the output beam is changed according to the entity's current refractive index being used. You can change the refractive index by applying another texture, editing the entity internals, or wire the `Index` port. The reflector can process many beams at the same time.

### Wire behavior
The wire port, when connected, overrides the internal value with priority, no matter of the value being passed. That way, you may set the internal to non-zero, and connect the wire port to zero. The entity will use the wire port. When both internal and port are zero, the entity will fill the ratio from the texture applied.