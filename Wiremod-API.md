### Documentation updates

[Do **NOT** edit this documentation manually. This page is automatically generated!][ref_autogen_page]

### What does this extension do?

The [wiremod][ref_wiremod] [Lua][ref_lua] extension [`Laser`][ref_addon] is designed to be used with [`Wire Expression2`][ref_exp2]
in mind and implements general functions for retrieving various values from a dominant source entity or database entries. 
Beware of the E2 [performance][ref_perfe2] though. You can create feedback loops for controlling source beam parameters.

### What is the [wiremod][ref_wiremod] [`Laser`][ref_addon] API then?

|      Beam data parameters      | Out | Description |
|:-------------------------------|:---:|:------------|
|![image][ref-e]:`laserGetDataBounceMax`(![image][ref-n])|![image][ref-n]|Returns the maximum allowed [`laser`][ref-7-laser] [`beam`][ref-14-beam] bounces|
|![image][ref-e]:`laserGetDataBounceRest`(![image][ref-n])|![image][ref-n]|Returns the remaining [`laser`][ref-7-laser] [`beam`][ref-14-beam] bounces|
|![image][ref-e]:`laserGetDataDamage`(![image][ref-n])|![image][ref-n]|Returns the remaining [`laser`][ref-7-laser] [`beam`][ref-14-beam] damage|
|![image][ref-e]:`laserGetDataDirect`(![image][ref-n])|![image][ref-v]|Returns the last [`laser`][ref-7-laser] [`beam`][ref-14-beam] direction [`vector`][ref-10-vector]|
|![image][ref-e]:`laserGetDataForce`(![image][ref-n])|![image][ref-n]|Returns the remaining [`laser`][ref-7-laser] [`beam`][ref-14-beam] force|
|![image][ref-e]:`laserGetDataIsReflect`(![image][ref-n])|![image][ref-n]|Returns the [`laser`][ref-7-laser] source [`reflect`][ref-8-reflect] flag|
|![image][ref-e]:`laserGetDataIsRefract`(![image][ref-n])|![image][ref-n]|Returns the [`laser`][ref-7-laser] source [`refract`][ref-9-refract] flag|
|![image][ref-e]:`laserGetDataLength`(![image][ref-n])|![image][ref-n]|Returns the [`laser`][ref-7-laser] source [`beam`][ref-14-beam] length|
|![image][ref-e]:`laserGetDataLengthRest`(![image][ref-n])|![image][ref-n]|Returns the remaining [`laser`][ref-7-laser] [`beam`][ref-14-beam] length|
|![image][ref-e]:`laserGetDataOrigin`(![image][ref-n])|![image][ref-v]|Returns the last [`laser`][ref-7-laser] [`beam`][ref-14-beam] origin [`vector`][ref-10-vector]|
|![image][ref-e]:`laserGetDataPointDamage`(![image][ref-n],![image][ref-n])|![image][ref-n]|Returns the [`laser`][ref-7-laser] [`beam`][ref-14-beam] node damage|
|![image][ref-e]:`laserGetDataPointForce`(![image][ref-n],![image][ref-n])|![image][ref-n]|Returns the [`laser`][ref-7-laser] [`beam`][ref-14-beam] node force|
|![image][ref-e]:`laserGetDataPointIsDraw`(![image][ref-n],![image][ref-n])|![image][ref-n]|Returns the [`laser`][ref-7-laser] [`beam`][ref-14-beam] node draw flag|
|![image][ref-e]:`laserGetDataPointNode`(![image][ref-n],![image][ref-n])|![image][ref-v]|Returns the [`laser`][ref-7-laser] [`beam`][ref-14-beam] node location [`vector`][ref-10-vector]|
|![image][ref-e]:`laserGetDataPointSize`(![image][ref-n])|![image][ref-n]|Returns the [`laser`][ref-7-laser] [`beam`][ref-14-beam] nodes count|
|![image][ref-e]:`laserGetDataPointWidth`(![image][ref-n],![image][ref-n])|![image][ref-n]|Returns the [`laser`][ref-7-laser] [`beam`][ref-14-beam] node width|
|![image][ref-e]:`laserGetDataRange`(![image][ref-n])|![image][ref-n]|Returns the [`laser`][ref-7-laser] [`beam`][ref-14-beam] traverse range|
|![image][ref-e]:`laserGetDataSource`(![image][ref-n])|![image][ref-e]|Returns the [`laser`][ref-7-laser] [`beam`][ref-14-beam] source [`entity`][ref-6-entity]|
|![image][ref-e]:`laserGetDataWidth`(![image][ref-n])|![image][ref-n]|Returns the remaining [`laser`][ref-7-laser] [`beam`][ref-14-beam] width|

|       Beam trace parameters       | Out | Description |
|:----------------------------------|:---:|:------------|
|![image][ref-e]:`laserGetTraceAllSolid`(![image][ref-n])|![image][ref-n]|Returns the [`last trace`][ref-5-last trace] all solid flag|
|![image][ref-e]:`laserGetTraceContents`(![image][ref-n])|![image][ref-n]|Returns the [`last trace`][ref-5-last trace] hit [`surface contents enums`][ref-21-surface contents enums]|
|![image][ref-e]:`laserGetTraceDispFlags`(![image][ref-n])|![image][ref-n]|Returns the [`last trace`][ref-5-last trace] hit [`surface displacement flag enums`][ref-15-surface displacement flag enums]|
|![image][ref-e]:`laserGetTraceEntity`(![image][ref-n])|![image][ref-e]|Returns the [`last trace`][ref-5-last trace] [`entity`][ref-6-entity]|
|![image][ref-e]:`laserGetTraceFraction`(![image][ref-n])|![image][ref-n]|Returns the [`last trace`][ref-5-last trace] used hit fraction `[0-1]`|
|![image][ref-e]:`laserGetTraceFractionLS`(![image][ref-n])|![image][ref-n]|Returns the [`last trace`][ref-5-last trace] fraction left solid `[0-1]`|
|![image][ref-e]:`laserGetTraceHit`(![image][ref-n])|![image][ref-n]|Returns the [`last trace`][ref-5-last trace] hit flag|
|![image][ref-e]:`laserGetTraceHitBox`(![image][ref-n])|![image][ref-n]|Returns the [`last trace`][ref-5-last trace] hit box `ID`|
|![image][ref-e]:`laserGetTraceHitGroup`(![image][ref-n])|![image][ref-n]|Returns the [`last trace`][ref-5-last trace] [`hit group enums`][ref-23-hit group enums]|
|![image][ref-e]:`laserGetTraceHitNoDraw`(![image][ref-n])|![image][ref-n]|Returns the [`last trace`][ref-5-last trace] hit no-draw brush|
|![image][ref-e]:`laserGetTraceHitNonWorld`(![image][ref-n])|![image][ref-n]|Returns the [`last trace`][ref-5-last trace] hit non-world flag|
|![image][ref-e]:`laserGetTraceHitNormal`(![image][ref-n])|![image][ref-v]|Returns the [`last trace`][ref-5-last trace] hit [`normal`][ref-12-normal] [`vector`][ref-10-vector]|
|![image][ref-e]:`laserGetTraceHitPos`(![image][ref-n])|![image][ref-v]|Returns the [`last trace`][ref-5-last trace] hit position [`vector`][ref-10-vector]|
|![image][ref-e]:`laserGetTraceHitSky`(![image][ref-n])|![image][ref-n]|Returns the [`last trace`][ref-5-last trace] hit sky flag|
|![image][ref-e]:`laserGetTraceHitTexture`(![image][ref-n])|![image][ref-s]|Returns the [`last trace`][ref-5-last trace] hit texture|
|![image][ref-e]:`laserGetTraceHitWorld`(![image][ref-n])|![image][ref-n]|Returns the [`last trace`][ref-5-last trace] hit world flag|
|![image][ref-e]:`laserGetTraceMatType`(![image][ref-n])|![image][ref-n]|Returns the [`last trace`][ref-5-last trace] [`material type enums`][ref-25-material type enums]|
|![image][ref-e]:`laserGetTraceNormal`(![image][ref-n])|![image][ref-v]|Returns the [`last trace`][ref-5-last trace] [`normal`][ref-12-normal] [`vector`][ref-10-vector]|
|![image][ref-e]:`laserGetTracePhysicsBone`(![image][ref-n])|![image][ref-n]|Returns the [`last trace`][ref-5-last trace] hit physics bone `ID`|
|![image][ref-e]:`laserGetTraceStartPos`(![image][ref-n])|![image][ref-v]|Returns the [`last trace`][ref-5-last trace] start position|
|![image][ref-e]:`laserGetTraceStartSolid`(![image][ref-n])|![image][ref-n]|Returns the [`last trace`][ref-5-last trace] start solid flag|
|![image][ref-e]:`laserGetTraceSurfaceFlags`(![image][ref-n])|![image][ref-n]|Returns the [`last trace`][ref-5-last trace] hit [`surface flags enums`][ref-22-surface flags enums]|
|![image][ref-e]:`laserGetTraceSurfacePropsID`(![image][ref-n])|![image][ref-n]|Returns the [`last trace`][ref-5-last trace] hit surface property `ID`|
|![image][ref-e]:`laserGetTraceSurfacePropsName`(![image][ref-n])|![image][ref-s]|Returns the [`last trace`][ref-5-last trace] hit surface property name|

|  Class configurations   | Out | Description |
|:------------------------|:---:|:------------|
|![image][ref-e]:`laserGetBeamDamage`()|![image][ref-n]|Returns the [`laser`][ref-7-laser] source [`beam`][ref-14-beam] damage|
|![image][ref-e]:`laserGetBeamForce`()|![image][ref-n]|Returns the [`laser`][ref-7-laser] source [`beam`][ref-14-beam] force|
|![image][ref-e]:`laserGetBeamIgnite`()|![image][ref-n]|Returns the [`laser`][ref-7-laser] source [`beam`][ref-14-beam] ignite|
|![image][ref-e]:`laserGetBeamLength`()|![image][ref-n]|Returns the [`laser`][ref-7-laser] source [`beam`][ref-14-beam] length|
|![image][ref-e]:`laserGetBeamMaterial`()|![image][ref-s]|Returns the [`laser`][ref-7-laser] source [`beam`][ref-14-beam] material|
|![image][ref-e]:`laserGetBeamPower`()|![image][ref-n]|Returns the [`laser`][ref-7-laser] source [`beam`][ref-14-beam] power|
|![image][ref-e]:`laserGetBeamSafety`()|![image][ref-n]|Returns the [`laser`][ref-7-laser] source [`beam`][ref-14-beam] safety|
|![image][ref-e]:`laserGetBeamWidth`()|![image][ref-n]|Returns the [`laser`][ref-7-laser] source [`beam`][ref-14-beam] width|
|![image][ref-e]:`laserGetDissolveType`()|![image][ref-s]|Returns the [`laser`][ref-7-laser] source [`dissolve`][ref-16-dissolve] type name|
|![image][ref-e]:`laserGetDissolveTypeID`()|![image][ref-n]|Returns the [`laser`][ref-7-laser] source [`dissolve`][ref-16-dissolve] type `ID`|
|![image][ref-e]:`laserGetEndingEffect`()|![image][ref-n]|Returns the [`laser`][ref-7-laser] source ending effect flag|
|![image][ref-e]:`laserGetForceCenter`()|![image][ref-n]|Returns the [`laser`][ref-7-laser] source force in center flag|
|![image][ref-e]:`laserGetKillSound`()|![image][ref-s]|Returns the [`laser`][ref-7-laser] source kill sound|
|![image][ref-e]:`laserGetNonOverMater`()|![image][ref-n]|Returns the [`laser`][ref-7-laser] source base [`entity`][ref-6-entity] material flag|
|![image][ref-e]:`laserGetPlayer`()|![image][ref-e]|Returns the [`laser`][ref-7-laser] unit player getting the kill credit|
|![image][ref-e]:`laserGetReflectRatio`()|![image][ref-n]|Returns the [`laser`][ref-7-laser] source [`reflection`][ref-20-reflection] ratio flag|
|![image][ref-e]:`laserGetRefractRatio`()|![image][ref-n]|Returns the [`laser`][ref-7-laser] source [`refraction`][ref-19-refraction] ratio flag|
|![image][ref-e]:`laserGetReportSize`()|![image][ref-n]|Returns the [`laser`][ref-7-laser] unit hit reports count|
|![image][ref-e]:`laserGetStartSound`()|![image][ref-s]|Returns the [`laser`][ref-7-laser] source start sound|
|![image][ref-e]:`laserGetStopSound`()|![image][ref-s]|Returns the [`laser`][ref-7-laser] source stop sound|
|![image][ref-e]:`laserIsBeam`()|![image][ref-n]|Returns true when [`entity`][ref-6-entity] can produce output beams|
|![image][ref-e]:`laserIsPrimary`()|![image][ref-n]|Returns true when [`entity`][ref-6-entity] has primary [`laser`][ref-7-laser] methods|
|![image][ref-e]:`laserIsSource`()|![image][ref-n]|Returns true when [`entity`][ref-6-entity] is an actual [`laser`][ref-7-laser] source|
|![image][ref-e]:`laserIsUnit`()|![image][ref-n]|Returns true when [`entity`][ref-6-entity] is registered as unit|

|              Other helper functions              | Out | Description |
|:-------------------------------------------------|:---:|:------------|
|`laserGetBeamIsPower`(![image][ref-n],![image][ref-n])|![image][ref-n]|Returns the flag indicating the power enabled threshold|
|`laserGetBeamPower`(![image][ref-n],![image][ref-n])|![image][ref-n]|Returns the calculated power by external width and damage|
|`laserGetDissolveID`(![image][ref-s])|![image][ref-n]|Converts [`dissolve`][ref-16-dissolve] type entry to the corresponding `ID`|
|`laserGetReflectBeam`(![image][ref-v],![image][ref-v])|![image][ref-v]|Returns the reflected [`vector`][ref-10-vector] by external [`incident`][ref-11-incident] and [`normal`][ref-12-normal]|
|`laserGetReflectDataID`(![image][ref-s])|![image][ref-n]|Returns the [`reflect`][ref-8-reflect] loop `ID` database entry when available|
|`laserGetReflectDataKey`(![image][ref-s])|![image][ref-s]|Returns the [`reflect`][ref-8-reflect] loop key database entry when available|
|`laserGetReflectDataRatio`(![image][ref-s])|![image][ref-n]|Returns the [`reflect`][ref-8-reflect] ratio database entry|
|`laserGetRefractAngleDeg`(![image][ref-n],![image][ref-n])|![image][ref-n]|Returns the [`interface`][ref-1-interface] [`critical angle`][ref-2-critical angle] between two [`media`][ref-4-media] in [`degrees`][ref-17-degrees]|
|`laserGetRefractAngleRad`(![image][ref-n],![image][ref-n])|![image][ref-n]|Returns the [`interface`][ref-1-interface] [`critical angle`][ref-2-critical angle] between two [`media`][ref-4-media] in [`radians`][ref-18-radians]|
|`laserGetRefractAngleRatio`(![image][ref-n],![image][ref-n])|![image][ref-n]|Returns the [`interface`][ref-1-interface] [`critical angle`][ref-2-critical angle] [`relative index`][ref-3-relative index] between two [`media`][ref-4-media]|
|`laserGetRefractBeam`(![image][ref-v],![image][ref-v],![image][ref-n],![image][ref-n])|![image][ref-v]|Returns the refracted [`vector`][ref-10-vector] by external [`incident`][ref-11-incident], [`normal`][ref-12-normal] and [`medium`][ref-13-medium] indices|
|`laserGetRefractDataContent`(![image][ref-s])|![image][ref-n]|Returns the [`refract`][ref-9-refract] loop [`surface content enum`][ref-24-surface content enum] database entry when available|
|`laserGetRefractDataID`(![image][ref-s])|![image][ref-n]|Returns the [`refract`][ref-9-refract] loop `ID` database entry when available|
|`laserGetRefractDataIndex`(![image][ref-s])|![image][ref-n]|Returns the [`refract`][ref-9-refract] index database entry|
|`laserGetRefractDataKey`(![image][ref-s])|![image][ref-s]|Returns the [`refract`][ref-9-refract] loop key database entry when available|
|`laserGetRefractDataRatio`(![image][ref-s])|![image][ref-n]|Returns the [`refract`][ref-9-refract] ratio database entry|
|`laserGetRefractIsNext`()|![image][ref-n]|Returns a flag indicating the [`beam`][ref-14-beam] exits the [`medium`][ref-13-medium] after being refracted|
|`laserGetRefractIsSame`()|![image][ref-n]|Returns a flag indicating the same [`refraction`][ref-19-refraction] indices arguments are present|

[ref-a]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-a.png
[ref-b]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-b.png
[ref-c]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-c.png
[ref-e]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-e.png
[ref-xm2]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xm2.png
[ref-m]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-m.png
[ref-xm4]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xm4.png
[ref-n]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-n.png
[ref-q]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-q.png
[ref-r]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-r.png
[ref-s]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-s.png
[ref-t]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-t.png
[ref-xv2]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xv2.png
[ref-v]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-v.png
[ref-xv4]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xv4.png
[ref-xrd]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xrd.png
[ref-xwl]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xwl.png
[ref-xft]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xft.png
[ref-xsc]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xsc.png
[ref-xxx]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-xxx.png
[ref-...]: https://raw.githubusercontent.com/dvdvideo1234/ZeroBraineProjects/master/ExtractWireWiki/types/type-....png

[ref_class_oop]: https://en.wikipedia.org/wiki/Class_(computer_programming)
[ref_entity]: https://wiki.garrysmod.com/page/Global/Entity
[ref_lua]: https://en.wikipedia.org/wiki/Lua_(programming_language)
[ref_exp2]: https://github.com/wiremod/wire/wiki/Expression-2
[ref_perfe2]: https://github.com/wiremod/wire/wiki/Expression-2#performance
[ref_addon]: https://en.wikipedia.org/wiki/Laser
[ref_wiremod]: https://wiremod.com/
[ref_autogen_page]: https://github.com/dvdvideo1234/ZeroBraineProjects/blob/master/ExtractWireWiki/api/laserbeam.lua
[ref-1-interface]: https://en.wikipedia.org/wiki/Interface_(matter)
[ref-2-critical angle]: https://en.wikipedia.org/wiki/Total_internal_reflection#Critical_angle
[ref-3-relative index]: https://en.wikipedia.org/wiki/Refractive_index
[ref-4-media]: https://en.wikipedia.org/wiki/Transmission_medium
[ref-5-last trace]: https://wiki.facepunch.com/gmod/Structures/TraceResult
[ref-6-entity]: https://wiki.facepunch.com/gmod/Entity
[ref-7-laser]: https://en.wikipedia.org/wiki/Laser
[ref-8-reflect]: https://en.wikipedia.org/wiki/Reflection_(physics)
[ref-9-refract]: https://en.wikipedia.org/wiki/Refraction
[ref-10-vector]: https://wiki.facepunch.com/gmod/Vector
[ref-11-incident]: https://en.wikipedia.org/wiki/Ray_(optics)
[ref-12-normal]: https://en.wikipedia.org/wiki/Normal_(geometry)
[ref-13-medium]: https://en.wikipedia.org/wiki/Optical_medium
[ref-14-beam]: https://en.wikipedia.org/wiki/Laser
[ref-15-surface displacement flag enums]: https://wiki.facepunch.com/gmod/Enums/DISPSURF
[ref-16-dissolve]: https://developer.valvesoftware.com/wiki/Env_entity_dissolver
[ref-17-degrees]: https://en.wikipedia.org/wiki/Degree_(angle)
[ref-18-radians]: https://en.wikipedia.org/wiki/Radian
[ref-19-refraction]: https://en.wikipedia.org/wiki/Refraction
[ref-20-reflection]: https://en.wikipedia.org/wiki/Reflection_(physics)
[ref-21-surface contents enums]: https://wiki.facepunch.com/gmod/Enums/CONTENTS
[ref-22-surface flags enums]: https://wiki.facepunch.com/gmod/Enums/SURF
[ref-23-hit group enums]: https://wiki.facepunch.com/gmod/Enums/HITGROUP
[ref-24-surface content enum]: https://wiki.facepunch.com/gmod/Enums/CONTENTS
[ref-25-material type enums]: https://wiki.facepunch.com/gmod/Enums/MAT
