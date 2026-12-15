---
title: Known Issues
---


**OpenGL is not supported**

The add-on needs the **Vulkan** backend on Windows and Linux. On OpenGL the panel shows a warning. Go to `Preferences > System > Display Graphics > Backend`, select Vulkan and start Blender again. On macOS the add-on uses Metal.


**Blender stops for approximately 40 seconds the first time that you set Clouds on**

Blender and the graphics driver build the shader programs of the clouds at that time. This occurs one time after you install or update the add-on, or after you update the graphics driver. Subsequent switches take approximately 2 seconds.


**Clouds are slow in the viewport**

Volumetric clouds are the heaviest part of the add-on. While you move the camera, the clouds are soft. The picture becomes sharp when the camera stops. For the settings that make the clouds faster, see [Quality](documentation.md#quality).


**The clouds of a scene from 3.0 look different**

Version 4.0 has a new cloud system. A scene that you made with 3.0 opens with the new clouds, and you must set them again. The download of live weather, the fog and the rain are not in this version.


**Object Shadows show nothing until you select a collection**

In the Scientific layout, `Objects` in the `Object Shadows` group of [Quality](documentation.md#quality) starts at `Collection`. With no collection selected, your objects cast no shadows on the ground, the sun shafts and the clouds. Select a collection, or select `All Objects`.


**Object Shadows are not available on macOS (Metal)**

The Metal backend of Blender does not fully support a GPU function that the object shadows need. The add-on finds this and keeps the object shadows off on Metal. All other functions work. When Blender corrects this, the object shadows come back without an update of the add-on.


**Blend into Atmosphere is experimental**

`Blend into Atmosphere` in the Objects section can give incorrect results in some scenes.


--------------------------

**Didn't find your answer?**

Visit our community support [Discord channel](https://discord.gg/wvzPVzj9Vr) for more help.
