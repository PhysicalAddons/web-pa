---
title: Known Issues
---


**OpenGL is not supported**

The add-on needs the **Vulkan** backend on Windows and Linux. On OpenGL the panel shows a warning. Go to `Preferences > System > Display Graphics > Backend`, select Vulkan and start Blender again. On macOS the add-on uses Metal.


**Clouds are the heaviest part of the add-on**

Volumetric clouds continue to be the heaviest part of the add-on, also for a fast GPU. We continue to make them faster.


**Object Shadows are slow in a scene with thousands of meshes**

In the Scientific layout, `Objects` in the `Object Shadows` group of [Quality](documentation.md#quality) starts at `All Objects`. In a large scene, select `Collection` and put only the necessary meshes in the collection.


**Color by Height works in Cycles only**

In EEVEE a sun lamp has one color for the full scene. A very tall object gets the light of its foot, from the bottom to the top.


**Blender 5.3: your own compositor effect does not show the atmosphere on objects**

This occurs when the effect starts with its own Render Layers node. Use the image input of the effect instead.


**Blend into Atmosphere is experimental**

`Blend into Atmosphere` in the Objects section can give incorrect results in some scenes.


--------------------------

**Didn't find your answer?**

Visit our community support [Discord channel](https://discord.gg/wvzPVzj9Vr) for more help.
