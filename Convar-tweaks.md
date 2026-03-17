## Customize unit visuals

Basically, you have two convar units prefixes depending on what you need to update:
```
laseremitter_mu > Prefix used to identify ***M***odel ***U***nit control ( change the unit model )
laseremitter_vu > Prefix used to identify ***V***isual ***U***nit control ( change the unit material )
```

These are the convar suffices. The prefix concatenated to the suffix defines the whole variable name
```
crystal   > Controls the crystal texture and model
reflector > Controls the reflector texture and model
splitter  > Controls the splitter texture and model
divider   > Controls the divider texture and model
sensor    > Controls the sensor texture and model
dimmer    > Controls the dimmer texture and model
splitterm > Controls the splitter multy texture and model
portal    > Controls the portal texture and model
parallel  > Controls the parallel multiple texture and model
filter    > Controls the filter texture and model
refractor > Controls the refractor texture and model
```
For example, if you need to modify the crystal default model, you must use "laseremitter_mucrystal" ( and `vu` for the texture sepectively ). These convars are automatically created for every unit being configured and registered via `LaserLib.RegisterUnit`

## Library internal variables for limits and realtime tweaks (server-controlled)

```
laseremitter_maxspltbc  > Maximum splitter output laser beams count
laseremitter_maxbmwidt  > Maximum beam width for all laser beams
laseremitter_maxbmdamg  > Maximum beam damage for all laser beams
laseremitter_maxbmforc  > Maximum beam force for all laser beams
laseremitter_maxbmleng  > Maximum beam length for all laser beams
laseremitter_maxbounces > Maximum surface bounces for the laser beam
laseremitter_maxforclim > Maximum force limit available to the welds
laseremitter_nspliter   > Controls the default splitter outputs count
laseremitter_xspliter   > Controls the default splitter X direction
laseremitter_yspliter   > Controls the default splitter Y direction
laseremitter_zspliter   > Controls the default splitter Z direction
laseremitter_ensounds   > Trigger this to enable or disable redirection sounds )
laseremitter_damagedt   > The time frame to pass between the beam damage cycles
laseremitter_vesfbeam   > Controls the beam safety velocity for the player pushed aside
laseremitter_nrassist   > Controls the area that is searched when drawing assist
laseremitter_timeasync  > Controls the time delta checked for asynchronous events
laseremitter_blholesg   > Black hole gravity curving interpolation segment length
laseremitter_wdhuecnt   > Hue step when using dispersion and splitting color components
laseremitter_wdrgbmar   > Hue compare margin for dispersion and splitting color components
```

## Library internal variables for limits and realtime tweaks ( independent )

```
laseremitter_maxrayast  > Maximum distance to compare the projection to the unit's center
laseremitter_lndiract   > How long will the direction of output beams be rendered
laseremitter_drwbmspd   > The speed used to render the beam in the main routine
laseremitter_effectdt   > Controls the time between effect drawings
```