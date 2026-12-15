---
title: Getting started
---

# Getting started

_Physical Atmosphere²_ (PA2) is a Blender add-on. It puts a full, realistic sky into your scene: the atmosphere, the sunlight, volumetric clouds, the sun, the moon, the planets and the stars. You can place the sun yourself, or you can give a real place, a date and a time on Earth. The add-on lights your scene to agree with the sky. All changes show immediately in the viewport.

## Requirements

- [Blender 5.2.0+](https://www.blender.org/)
- The **Vulkan** backend on Windows and Linux (`Preferences > System > Display Graphics > Backend`). The add-on does not support OpenGL. On OpenGL the panel shows a warning. On macOS the add-on uses Metal.

|                    | Atmosphere only | Clouds* |
| ------------------ | --------------- | ------ |
| **Specs**          | A GPU that runs Blender 5.2 well. An integrated GPU or a laptop is sufficient. | A desktop GPU: RTX 3060, RX 6600 or better. |
| **What to expect** | **It runs on almost all computers.** The sky, the sun, the moon, the planets and the stars update in real time. | **Clouds are slow in the viewport.** Volumetric clouds are the heaviest part of the add-on, also for a fast GPU. While you move the camera, the clouds are soft. The picture becomes sharp when the camera stops. |

_\*We continue to make the clouds faster in the viewport._

## Installation

???+ info
    You can buy "Physical Atmosphere²" only on [Superhive](https://superhivemarket.com/products/physical-atmosphere/) (formerly Blender Market). Get the latest version there.

Physical Atmosphere² is a **Blender extension**:

- Download the `physical_atmosphere2_v[version].zip` file.
- Open Blender.
- **Drag and drop** the .zip file into the Blender window and confirm.

As an alternative, go to `Edit > Preferences > Get Extensions`. Click the arrow in the top-right corner, select `Install from Disk...` and find the .zip file.

!!! note "Permissions"
    During the installation, Blender shows two permissions that the extension asks for:

    - **Network**: the add-on downloads optional NASA maps of the Earth and of the Milky Way, and it can find your location. All other functions work offline. The Earth maps that come with the add-on work offline too.
    - **Files**: the add-on saves the maps that it downloads into a folder on your disk.

## First Run

- In the 3D Viewport, open the [Sidebar](https://docs.blender.org/manual/en/latest/interface/window_system/regions.html#sidebar) (the _N Panel_) and click the **Atmosphere²** tab.
- Click the `Add Atmosphere` button.
- The sky shows and the panel fills with settings. The same panel is in `Properties > World`.

!!! summary "What does the add-on do when you add the atmosphere?"
    The add-on makes its own World for the active scene. From then on, the add-on renders the sky and the sunlight and keeps them up to date. It does not change your exposure, your white balance or your viewport. `Remove Atmosphere` at the end of the panel removes all of it again.

## Choose your interface layout

Two buttons at the top of the panel select how much of the add-on you see:

- **Artistic** shows the controls that an artist uses most: colors, intensities, sizes and positions. This layout is the default.
- **Scientific** shows all controls: the physical models, the coefficients, water, and the Quality section.

The [documentation](documentation.md) describes the two layouts. It marks the controls that only the Scientific layout shows.

## A quick tour (Artistic layout)

The panel has four parts.

**Sky**

- **Sun** sets the direction, the color, the intensity and the size of the sun. You can also drag the handle of the sun in the viewport.
- **Atmosphere** sets the air, the haze and the ozone. `Refraction` bends the light near the horizon.
- **Clouds** has two cloud layers. For each layer you set how much of the sky it covers and which kind of cloud it shows.
- **Planets** shows the planets. They are off in a new atmosphere.

**Night Sky**

- **Moon** sets the direction, the size and the brightness of the moon.
- **Stars** sets the brightness of the stars and of the Milky Way.
- **Airglow**, **Aurora** and **Light Pollution** add the other lights of the night sky.

**Scene**

- **Observer** selects how you place the sun and the moon. `Manual` lets you place them yourself. `Earth` uses a real place, a date and a time. In `Earth` you can search for your city.
- **Ground** sets the color, the city lights, the height and the roughness of the ground. Earth maps come with the add-on.
- **Objects** blends your 3D objects into the air.
- **Flight Path** and **Overlay** show the path of a spacecraft and helpers in the viewport.

**Picture**

- **Exposure & Color** sets the exposure and the white balance. `Exposure` starts at the value of your scene.

Each section has a `Reset` button at its end. `Reset` puts the values of the section back and does not change an `On | Off` switch. To put one value back to its default, hold the pointer above the field and press ++backspace++.

When you want more control, change to **Scientific** and read the [documentation](documentation.md).
