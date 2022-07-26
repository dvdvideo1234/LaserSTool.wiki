### Description
This wiki is designed to familiarize you with this addon elements and how to use them

![](https://raw.githubusercontent.com/dvdvideo1234/LaserSTool/main/data/laseremitter/tools/pictures/screenshot.jpg)

### Integrated options
I cannot use some of these options for specific various reasons that are given here below:
1. [`env_laser`](https://developer.valvesoftware.com/wiki/Env_laser) Does damage and cannot start in anything solid.
When starts inside solid will not do damage as requested. This leaves refraction out of the equation.
2. [`env_beam`](https://developer.valvesoftware.com/wiki/Env_beam) Is limited between two entities point in space.
Parenting does not work and needs a workaround that is not preferred with a [`wire-able`](https://github.com/wiremod) entity.
Reflection and refraction must create a new dedicated entity and this will hog memory and performance.
1. [`env_portal_laser`](https://developer.valvesoftware.com/wiki/Env_portal_laser) This is the most preferred functionality
for the laser emitter and it is as close as possible but available only in [Portal2](https://developer.valvesoftware.com/wiki/Portal_2).
Currently do not know if it is limited to only `laser_emitter_center.mdl` and `laser_emitter.mdl` models. Damage boolean is
not preferred and can be lethal that kills the player in one go or non-lethal which pushes them to the side.

### Finding the dedicated entities
The dedicated entities are located in `Entities` tab then select `Laser` from the list on the left.

![entities](https://raw.githubusercontent.com/dvdvideo1234/LaserSTool/main/data/laseremitter/tools/pictures/sents/entities.jpg)

### Known behavior
I know this must enter the glass medium then travel across the air gap inside, but I cannot update the exit location accurately because the game does not fill up fraction left solid value of the trace for regular props, so currently this is the close it can get. From performance point of view this implementation is chosen as it requires only one trace to update entity exit or internal reflection point using entity's bounding radius as offset.
![tube](https://raw.githubusercontent.com/dvdvideo1234/LaserSTool/main/data/laseremitter/tools/pictures/tube_refraction.jpg)

### How to install
Just clone this repository in your addons folder or subscribe to it in the workshop [here](https://steamcommunity.com/sharedfiles/filedetails/?id=2546685571).
