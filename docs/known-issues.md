---
title: Known Issues
---


**OpenGL is not supported**

The add-on needs the **Vulkan** backend on Windows and Linux. On OpenGL the panel shows a warning. Go to `Preferences > System > Display Graphics > Backend`, select Vulkan and start Blender again. On macOS the add-on uses Metal.


**Clouds are the heaviest part of the add-on**

Volumetric clouds continue to be the heaviest part of the add-on, also for a fast GPU. We continue to make them faster.


**Object Shadows show nothing until you select a collection**

In the Scientific layout, `Objects` in the `Object Shadows` group of [Quality](documentation.md#quality) starts at `Collection`. With no collection selected, your objects cast no shadows on the ground, the sun shafts and the clouds. Select a collection, or select `All Objects`.


**Object Shadows are not available on macOS (Metal)**

The Metal backend of Blender does not fully support a GPU function that the object shadows need. The add-on finds this and keeps the object shadows off on Metal. All other functions work. When Blender corrects this, the object shadows come back without an update of the add-on.


**Blend into Atmosphere is experimental**

`Blend into Atmosphere` in the Objects section can give incorrect results in some scenes.


--------------------------

**Didn't find your answer?**

Visit our community support [Discord channel](https://discord.gg/wvzPVzj9Vr) for more help.
