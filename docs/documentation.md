!!! tip ""
    Is this your first time here? The [Getting Started](getting-started.md) page shows how to install the add-on and how to add an atmosphere.

This page follows the panel from the top to the bottom. It describes version **4.1.0**. The [Glossary](glossary.md) page explains the technical terms with pictures.

* [The panel](#the-panel)
* [Sun](#sun)
* [Atmosphere](#atmosphere)
* [Clouds](#clouds)
* [Planets](#planets)
* [Moon](#moon)
* [Stars](#stars)
* [Airglow](#airglow)
* [Aurora](#aurora)
* [Light Pollution](#light-pollution)
* [Observer](#observer)
* [Ground](#ground)
* [Objects](#objects)
* [Flight Path](#flight-path)
* [Overlay](#overlay)
* [Exposure & Color](#exposure)
* [Post Processing](#post-processing)
* [Quality](#quality)

!!! note "The add-on does not change your scene"
    When you click `Add Atmosphere`, the add-on keeps the exposure, the white balance and the viewport of your scene. `Remove Atmosphere` restores the world and the color settings that the scene had before.



## The panel

The panel is in the sidebar of the 3D Viewport, on the `Atmosphere²` tab. The same panel is in `Properties > World`.

![The panel in the Artistic layout, with all sections closed](img/documentation/panel.png){ width="300" loading=lazy }

### Layouts

Two buttons at the top of the panel select the layout:

- `Artistic` shows the controls that an artist uses most: colors, intensities, sizes and positions. This layout is the default.
- `Scientific` shows all controls. It adds the physical models, the coefficients and the [Quality](#quality) section.

The two layouts change the same scene. You can change the layout at any time, and the picture stays the same.

Some controls have a different name in the Scientific layout. This page gives the two names.

On this page, two marks show where a control is:

- *(Scientific)* marks a control that only the Scientific layout shows.
- *(Advanced)* marks a control that the Artistic layout shows only when the section is set to `Advanced`. The Scientific layout always shows it.

### Sections

The panel has four parts. Each part has sections:

- **Sky** has Sun, Atmosphere, Clouds and Planets.
- **Night Sky** has Moon, Stars, Airglow, Aurora and Light Pollution.
- **Scene** has Observer, Ground, Objects, Flight Path and Overlay.
- **Picture** has Exposure & Color and Post Processing. The Scientific layout adds Quality.

Click the name of a section to open it or to close it.

### Switches

Most sections and groups start with a row of buttons:

- `On | Off` sets a section or a group on or off. A section that is off keeps its values.
- `Off | Simple | Advanced` does the same. `Simple` shows the main controls. `Advanced` shows all controls of the section.
- `Realistic | Artistic` selects the source of a color or of an intensity. `Realistic` uses measured data of the Earth. `Artistic` shows the color and the values for you to set.

### Values

For an intensity, a size or a density, the value 1 is the real value. For example, a `Sun Size` of 2 shows the sun at two times its true size.

### Reset and default values

Each section has a `Reset` button at its end.

- `Reset` puts the values, the colors and the choices of the section back to the values of a new atmosphere.
- `Reset` does not change an `On | Off` switch. A section that is on stays on. A group that is off stays off.
- To put one value back to its default, hold the pointer above the field and press ++backspace++.
- Press ++ctrl+z++ to undo a reset.

The button at the left of `Reset` opens this page.

### The end of the panel

The last rows of the panel show the status of the add-on and its version. `Remove Atmosphere` removes the atmosphere from the scene.



## Sun

This section sets the direction, the light and the size of the sun. The switch at the top of the section shows or hides the sun.

![The Sun section in the Artistic layout](img/documentation/sun.png){ width="300" style="vertical-align: top;" loading=lazy } ![The Sun section in the Scientific layout](img/documentation/sun-scientific.png){ width="300" style="vertical-align: top;" loading=lazy }

*Left: the Artistic layout. Right: the Scientific layout.*

- `Light` selects the light of the sun. `Realistic` is the real sun. `Artistic` adds `Sun Color` and `Sun Intensity`.
- `Sun Intensity` scales all that the sun lights. The value 1 is the real sun.
- `Sun Elevation` is the height of the sun above the horizon.
- `Sun Rotation` turns the sun around the horizon.
- `Sun Size` shows the sun larger or smaller than its true size. The position of the sun does not change.

`Sun Elevation` and `Sun Rotation` show when the [Observer](#observer) is set to `Manual`. You can also drag the handle of the sun in the viewport. When the Observer is set to `Earth`, the date and the place set the direction of the sun.

### Sun in the Scientific layout

The Scientific layout has the groups `Direction`, `Light`, `Disc`, `Scene Lamp` and `Readout`.

- `Direction` has `Vertical` and `Horizontal`. They are the same values as `Sun Elevation` and `Sun Rotation`.
- `Light` is a list of four sources. `Realistic` is the measured spectrum of the real sun. `Blackbody` is a glowing body with a `Temperature (K)`. `Blender Sun` is the sun of the Sky Texture of Blender. `Artistic Sun` has a `Color` and a `Brightness`.
- `Spectral Samples` is the number of wavelengths that the add-on uses for the sunlight.
- `Size` in the `Disc` group is the same value as `Sun Size`.
- `Energy Conservation` keeps the light of the sun the same when the disc becomes larger. The larger disc is then less bright.
- `Distance (km)` and `Radius (km)` set the distance and the radius of the sun when the Observer is set to `Manual`.
- `Scene Lamp` holds a Sun light of your scene. The add-on keeps the direction and the angular size of this light the same as the sun.
- `Create Synced Sun Lamp` *(empty slot)* makes such a light. When the slot is empty, Blender uses the sun of the world.
- `Physical Energy` *(with a light in the slot)* sets the strength and the color of the light from the atmosphere. Thus the light becomes weak and red when the sun is low.
- `Color by Height` *(Cycles, with `Physical Energy`)* changes the color of the sunlight with the height of your objects. A very tall object is orange at its foot and white at its top at a low sun. The effect shows on tall objects and in a small world, for example at the `World Scale` 1:10,000. The add-on puts a transparent sheet between your objects and the sun. The viewport shows the outline of the sheet. In EEVEE a light has one color for the full scene.
- `Readout` shows the radiance, the luminance and the illuminance of the sun, and the solar constant.

Read more on Wikipedia: [black-body radiation](https://en.wikipedia.org/wiki/Black-body_radiation), [solar constant](https://en.wikipedia.org/wiki/Solar_constant), [luminance](https://en.wikipedia.org/wiki/Luminance), [illuminance](https://en.wikipedia.org/wiki/Illuminance).



## Atmosphere

This section sets the air of the planet. The switch at the top of the section sets the air, the aerosols and the ozone on or off together. The clouds, the airglow, the aurora and the ground stay.

![The Atmosphere section in the Artistic layout](img/documentation/atmosphere.png){ width="300" style="vertical-align: top;" loading=lazy } ![The Atmosphere section in the Scientific layout](img/documentation/atmosphere-scientific.png){ width="300" style="vertical-align: top;" loading=lazy }

*Left: the Artistic layout. Right: the Scientific layout.*

### Air

The air gives the sky its blue color by day and its red color at sunset.

- `Off | Realistic | Artistic` selects the air. `Realistic` is the air of the Earth.
- `Color` *(Artistic air)* is the color that the air scatters. A redder color gives a sky as on Mars. White gives a gray haze.
- `Density` *(Artistic air)* is the quantity of air. The value 1 is the air of the Earth.
- `Scale Height (km)` *(Artistic air)* sets how high the air goes. The value 8.46 is the air of the Earth.

### Aerosols

Aerosols are the dust, the smoke and the salt in the air. They make the haze.

- `Off | Realistic | Artistic` selects the aerosols. `Realistic` uses measured types of air.
- `Density` is the quantity of haze. The value 0.3 is a clear day. The value 1 is a hazy day.
- `Color` *(Artistic aerosols)* is the color that the haze scatters.
- `Scale Height (km)` *(Artistic aerosols)* sets how high the haze goes. A low value gives a thin layer near the ground.
- `Anisotropy` *(Artistic aerosols)* sets where the haze glows. A high value collects the glow around the sun. A low value spreads the glow across the sky.

### Ozone

Ozone makes the blue of the twilight and of the zenith deeper.

- `Off | Realistic | Artistic` selects the ozone. `Realistic` is the ozone of the Earth.
- `Density` is the quantity of ozone. The value 1 is a typical quantity for the Earth.
- `Color` *(Artistic ozone)* is the color that the ozone leaves in the light.

### Refraction

The air bends the light near the horizon. Thus the low sun becomes flat, and it stays visible for a short time after it sets. Refraction is off in a new atmosphere.

- `Strength` scales the bend of the light. The value 1 is the real bend.
- `Mirage` adds a layer of warm air that makes a mirage of the low sun. The choices are `Off`, `Weak`, `Duct` and `Strong`.
- `Shimmer` moves the picture as hot air does. The edge of a low sun ripples and the stars twinkle.
- `Green Flash` splits the colors at the rim of the low sun.

### Atmosphere in the Scientific layout

- `Multiple Scattering` is the light that scatters in the air more than one time. It prevents a sky that is too dark near sunset. Keep it on.
- `Rayleigh` is the air. The choices are `Off`, `Earth Air` and `Coefficients`. `Coefficients` shows the scattering for red, green and blue, and `Scale Height (km)`.
- `Aerosols` has the choices `Off`, `Realistic` and `Coefficients`.
- `Profile` *(Realistic aerosols)* selects one of ten measured types of air, from `Antarctic` to `Urban`.
- `Turbidity` is the quantity of haze. It is the same value as `Density` in the Artistic layout.
- `Ozone` has the choices `Off`, `Earth` and `Coefficients`. `Amount` is the same value as `Density` in the Artistic layout.
- `Refraction` has the choices `Off`, `Simple` and `Advanced`. `Simple` shows the controls of the Artistic layout. `Advanced` shows the controls below.

The `Advanced` controls of `Refraction` are these:

- `Ray March` bends each ray step by step through the air. Mirages, the view from orbit and the lifted ground need it.
- `Mirage Layers` adds the layers of warm and cold air near the ground.
- `Ground ΔT (K)` and `Layer Height (m)` set the layer at the ground. A positive value is ground that the sun heated.
- `Inversion` adds a warm layer higher up. The choices are `None`, `Mock Mirage`, `Duct`, `Sub-duct / Santa Ana` and `Custom`.
- `Base (m)`, `Thickness (m)` and `ΔT (K)` set the `Inversion` layer.
- `Wave Height (m)`, `Wavelength (m)`, `Wave Vertical (m)`, `Wave Gain` and `Wave Steepness` put slow waves on the layers.
- `Shimmer` has `Cn² (×1e-14)` for its strength, `Wind (m/s)`, `Wind From (°)`, `Updraft (m/s)` and `Heat Blur`.
- `Dispersion (Green Flash)` is the same switch as `Green Flash`.
- `Sub-Frame Dither` makes the bands smooth where a mirage folds the sun.

Read more on Wikipedia: [Rayleigh scattering](https://en.wikipedia.org/wiki/Rayleigh_scattering), [aerosol](https://en.wikipedia.org/wiki/Aerosol), [ozone layer](https://en.wikipedia.org/wiki/Ozone_layer), [scale height](https://en.wikipedia.org/wiki/Scale_height), [atmospheric refraction](https://en.wikipedia.org/wiki/Atmospheric_refraction), [mirage](https://en.wikipedia.org/wiki/Mirage), [green flash](https://en.wikipedia.org/wiki/Green_flash), [astronomical seeing](https://en.wikipedia.org/wiki/Astronomical_seeing).



## Clouds

This section sets the volumetric clouds. The clouds are in two layers. The switch at the top of the section sets the clouds on or off.

![The Clouds section](img/documentation/clouds.png){ width="300" loading=lazy }

- `Preset` is a menu of cloud presets. `Default` is the preset that comes with the add-on.
- `Cloud Editor` shows or hides the [Cloud Editor](#cloud-editor) tab of the sidebar.

### Global Settings

- `Clouds Rotation` turns the clouds around the axis of the planet. Use it to move a different part of the cloud map above the scene.
- `Animation Speed` sets how fast the clouds move when the timeline plays. The value 1 is real time. The value 0 gives clouds that do not move.

### Layers

The list shows the two cloud layers:

- `Heaped clouds` is the low layer, from 1 km to 4 km. Its cloud types are Fair Cumulus, Cumulus, Altostratus and Stratus.
- `Layered clouds` is the high layer, from 9 km to 11 km. Its cloud types are Cirrus, Cirrostratus, Cirrostratus B and Cirrostratus C.

The eye button of a layer shows or hides the layer. A hidden layer keeps its values. Click a layer to see its settings below the list.

### Coverage

- `Amount` is the part of the sky that the layer covers, in percent. A new atmosphere has 50 % for each layer.
- `Map` selects where on the planet the layer can have clouds. `None` gives the same coverage at all places. `Built-in` is the map of the add-on. `Custom` is your own image of the full planet.

### Type

- The `Type` slider selects the kind of cloud of the layer. The slider shows the name of the cloud type.
- The value 0 is the first cloud type of the layer. The value 1 is the last cloud type. Between two cloud types, the clouds are a blend of the two.
- `Variation` sets how much the kind of cloud changes from place to place. The value 0 gives the same kind at all places.
- `Map` selects the map that `Variation` uses. `None`, `Built-in` and `Custom` are the choices. In a `Custom` image, black is the first cloud type and white is the last.

A new atmosphere has a `Type` of 0 and a `Variation` of 0. Thus the low layer shows Fair Cumulus and the high layer shows Cirrus.

### Cloud Editor

The `Cloud Editor` button shows a second tab in the sidebar. On that tab you change the cloud types of each layer.

![The Cloud Editor tab](img/documentation/cloud-editor.png){ width="300" loading=lazy }

- `Preset` is the same menu as in the Clouds section. You can save the cloud types of the scene as a preset, and you can load a preset file.
- The layer list selects the layer to change.
- `Curl` moves the small forms of the clouds of the layer in swirls. It gives wisps.
- `Sheet at a Distance` draws the far part of the layer as a thin sheet. Use it for flat layer clouds.
- `Cloud Types` lists the four cloud types of the layer. Click a cloud type to change it.

Each cloud type has these controls:

- The name field holds the name of the cloud type. The `Type` slider of the Clouds section shows this name.
- `Load` puts a cloud type file into the slot. `Save` saves the cloud type as a file.
- `Pattern` is the image that gives the cloud type its forms across the sky.
- `Set Tile Size (km)` is the length of one repeat of the patterns. All cloud types of the layer use this size.
- `Base (km)` is the height of the base of the cloud type above the ground.
- `Thickness (km)` is the distance from the base to the top. A thick cloud type renders slower.
- `Height Profile` is a curve that sets the density of the cloud from its base to its top.
- `Blend Profiles` blends the height profile of this cloud type into that of the next cloud type.
- `Density (1/m)` sets how much light the cloud stops. A larger value gives a darker, more solid cloud.
- `Erosion Depth` sets how deep the noise cuts into the cloud. The value 0 gives smooth forms. The value 1 gives ragged forms with holes.
- `Edge Sharpness` sets how hard the edge of the cloud is.
- `Reset Defaults` puts back the cloud type that comes with the add-on.

In the Cloud Editor, ++backspace++ above a field gives the value that the cloud type came with.

The `Global Settings` of the Cloud Editor apply to all cloud layers:

- `Roundness` sets the shape of the small cloud forms. The value 1 gives round forms. The value 0 gives sharp creases.
- `Octaves`, `Periods`, `Lacunarity` and `Persistence` set the noise that makes the small forms.
- `Curl Size (km)` is the size of the swirls.
- `Droplet Optics` makes the clouds scatter the sunlight as water droplets do. It adds the bright ring around the sun, the fogbow and the glory.

You can show one cloud type alone across the full sky. While this view is on, the Clouds section shows a warning with an `Off` button.

Read more on Wikipedia: [cumulus](https://en.wikipedia.org/wiki/Cumulus_cloud), [stratus](https://en.wikipedia.org/wiki/Stratus_cloud), [altostratus](https://en.wikipedia.org/wiki/Altostratus_cloud), [cirrus](https://en.wikipedia.org/wiki/Cirrus_cloud), [cirrostratus](https://en.wikipedia.org/wiki/Cirrostratus_cloud), [fog bow](https://en.wikipedia.org/wiki/Fog_bow), [glory](https://en.wikipedia.org/wiki/Glory_(optical_phenomenon)).



## Planets

This section shows the planets from Mercury to Neptune. `Off | Simple | Advanced` at the top of the section sets the planets on or off.

![The Planets section in the Artistic layout](img/documentation/planets.png){ width="300" style="vertical-align: top;" loading=lazy } ![The Planets section in the Scientific layout](img/documentation/planets-scientific.png){ width="300" style="vertical-align: top;" loading=lazy }

*Left: the Artistic layout. Right: the Scientific layout.*

- `Planets Size` shows the planets larger or smaller than their true size. Their positions do not change.
- `Planets Intensity` scales the light of a planet that is too small to show a disc.
- The row of planet names *(Advanced)* selects one planet. The controls below it are for that planet.
- `Elevation` and `Rotation` *(Advanced)* place the planet when the [Observer](#observer) is set to `Manual`.
- `Radius (km)` and `Distance (km)` *(Advanced)* set the size and the distance of the planet.
- `Own Orientation` *(Advanced)* gives the planet a pole direction that you set.
- `Light and Eclipses` *(Advanced)* lets a planet near the Earth light the sky, the clouds and the ground, and cover the sun. It is on by default. See [Planets near the Earth](#planets-near-the-earth).

When the Observer is set to `Earth`, the planets are at their real positions for the place, the date and the time.

### Planets near the Earth

At their real distances, the planets do not change the light of your scene. Decrease the `Distance (km)` of a planet, for example to the distance of the moon, and these effects start automatically:

- The planet lights the sky, the clouds and the ground. This light is soft and makes no cloud shadows.
- The planet can cover the sun. The rings of Saturn cast their shadow too.
- The Earth casts its shadow on the planet and on the rings of Saturn.
- The planets and the moon cast shadows on each other, and a near planet lights their dark sides.

### Planets in the Scientific layout

In the Scientific layout the section has an `On | Off` switch, and all its controls show. The groups are `Appearance`, `Gas Giant Haze`, `Saturn`, `Saturn's Rings` and `Distance & Size`.

- `Brightness` in the `Appearance` group is the same value as `Planets Intensity`. `Size` is the same value as `Planets Size`.
- `Disc Brightness` scales the sunlight on the planets. The value 1 is the measured light. It is the default. A scene from a version before 4.1.0 keeps its value of 10.
- `Gas Giant Haze` has `Scattering` and `Scale Height`. They set the blue rim of the gas giants.
- `Textured Disc` in the `Saturn` group shows Saturn with its bands.
- `Position` *(Observer `Earth`)* selects the source of the position of Saturn. `Accurate (Cassini era)` agrees with the Cassini flight paths.
- `Distance & Size` has a list of the planets. `Distance (km)`, `Radius (km)` and `Own Orientation` below the list are for the planet that you select.
- `Saturn's Rings` has `Brightness`, `Unlit Side`, `Light from Saturn`, `Saturn Light Alignment` and `Ring Light on Saturn`. The value 1 is the real value for each.



## Moon

The moon shows its correct phase and its real face. `Off | Simple | Advanced` at the top of the section sets the moon on or off.

![The Moon section in the Artistic layout](img/documentation/moon.png){ width="300" style="vertical-align: top;" loading=lazy } ![The Moon section in the Scientific layout](img/documentation/moon-scientific.png){ width="300" style="vertical-align: top;" loading=lazy }

*Left: the Artistic layout. Right: the Scientific layout.*

- `Moon Elevation` and `Moon Rotation` place the moon when the [Observer](#observer) is set to `Manual`. You can also drag the handle of the moon in the viewport.
- `Moon Size` shows the moon larger or smaller than its true size. The light of the moon does not change.
- `Sunlight on Moon` scales the brightness of the sunlit side.
- `Moon Color` multiplies the color of the moon and of its light on the scene. White keeps the moon as it is.
- `Earthshine` *(Advanced)* scales the faint light on the dark side.
- `Moonlight on Scene` *(Advanced)* scales the light of the moon on the sky, the ground and the clouds. The disc of the moon does not change.
- `Moon Cloud Shadows` *(Advanced)* lets the clouds shade each other from the moon, as they do from the sun. It costs render time only on moonlit clouds.
- `Radius (km)` and `Distance (km)` *(Advanced)* set the size and the distance of the moon when the Observer is set to `Manual`.
- `Own Orientation` *(Advanced)* gives the moon a pole direction and a `Spin` that you set.

When the Observer is set to `Earth`, the moon is at its real position.

In a lunar eclipse, the light on the moon goes through the air of the planet. Thus the settings of the [Atmosphere](#atmosphere) change the color of the eclipse. The light of the moon on your scene becomes dark and red too.

In the Scientific layout the section has an `On | Off` switch, and all its controls show. The controls have shorter names and are in three groups:

- `Direction` has `Vertical`, `Horizontal` and `Own Orientation`. `Vertical` and `Horizontal` are the same values as `Moon Elevation` and `Moon Rotation`.
- `Light` has `Sunlight`, `Earthshine`, `Color`, `Light on Planet` and `Cloud Shadows`. `Light on Planet` is the same value as `Moonlight on Scene`.
- `Disc` has `Size`, `Distance (km)` and `Radius (km)`.

Read more on Wikipedia: [lunar phase](https://en.wikipedia.org/wiki/Lunar_phase), [earthshine](https://en.wikipedia.org/wiki/Earthlight_(astronomy)).



## Stars

The stars are at their real positions. `Off | Simple | Advanced` at the top of the section sets the stars on or off.

![The Stars section in the Artistic layout](img/documentation/stars.png){ width="300" style="vertical-align: top;" loading=lazy } ![The Stars section in the Scientific layout](img/documentation/stars-scientific.png){ width="300" style="vertical-align: top;" loading=lazy }

*Left: the Artistic layout. Right: the Scientific layout.*

- `Stars Intensity` scales the brightness of the stars. The value 1 is the real brightness. Increase it when the stars are too faint at your exposure.
- `Sky Orientation` tips the stars and the Milky Way. `Sky Spin` turns them around the pole of the sky.
- `Points | Glow` *(Advanced)* selects how the add-on draws a star. `Points` draws each star as one sharp pixel. `Glow` draws a soft star image, and a bright star gets a small disc and a halo.
- `Star Size (arcmin)` *(Advanced, `Glow`)* is the size of the star image.
- `Starlight in Air` *(Advanced)* scales the faint light that the stars add to the air and to the ground.
- `Milky Way` has its own `On | Off` switch and an `Intensity`. The value 1 is the real brightness.
- `Texture` *(Advanced)* holds the image of the Milky Way. The download button next to the slot gets sharper versions from NASA.

!!! tip "A night sky that stays black"
    At a daylight exposure the stars are too faint to see. Decrease `Day / Night Contrast` in [Exposure & Color](#exposure), or increase the exposure.

### Stars in the Scientific layout

In the Scientific layout the section has an `On | Off` switch, and all its controls show.

- `Stars Type` has the choices `Points` and `PSF`. `PSF` is the same as `Glow`.
- `Quality` *(`PSF`)* goes from `Draft` to `Precise`. A higher quality draws more of the halo and costs more.
- `Star Image (arcmin)` is the same value as `Star Size (arcmin)`.
- `Brightness` is the same value as `Stars Intensity`. `Starlight MS` is the same value as `Starlight in Air`.
- `Spin` below `Sky Orientation` is the same value as `Sky Spin`.
- `Coordinates` *(`Milky Way` on)* tells the add-on how your Milky Way image is laid out. `Galactic` is the usual Milky Way panorama. `Celestial (equatorial)` agrees with star maps.

Read more on Wikipedia: [Milky Way](https://en.wikipedia.org/wiki/Milky_Way), [point spread function](https://en.wikipedia.org/wiki/Point_spread_function), [galactic coordinates](https://en.wikipedia.org/wiki/Galactic_coordinate_system), [equatorial coordinates](https://en.wikipedia.org/wiki/Equatorial_coordinate_system).



## Airglow

Airglow is the faint light of the night sky itself. You can see it on a clear night with no moon. The switch at the top of the section sets the airglow on or off.

The air high above the ground makes this light. By day, the sunlight gives energy to the atoms of the upper air. At night, the atoms release this energy as light. Each type of atom glows in its own color and at its own height:

- Oxygen gives a green layer at approximately 95 km.
- Sodium gives a yellow layer at approximately 92 km.
- Oxygen gives a red layer at approximately 250 km.

From the ground, airglow is a weak glow that is brightest near the horizon. From orbit, it is a thin colored band above the edge of the planet. Airglow is not the aurora: it is there each night, at all places on the planet.

![The Airglow section](img/documentation/airglow.png){ width="300" loading=lazy }

- `Airglow Intensity` scales the light of all layers. The value 1 is the real brightness.
- `Colors` selects the source of the colors. `Realistic` gives each layer the color of its wavelength. `Artistic` shows a `Color` for each layer.
- `Green Glow`, `Yellow Glow` and `Red Glow` are the three layers. Each layer has its own `On | Off` switch.
- `Wavelength (nm)` sets the color of a layer.
- `Height (m)` is the height where the layer is brightest.
- `Width (m)` is the thickness of the layer. A thin layer shows as a sharp arc at the edge of the planet.

The Scientific layout shows the three layers as a list. It adds `Emission (VER)`, the brightness of one layer.

Read more on Wikipedia: [airglow](https://en.wikipedia.org/wiki/Airglow).



## Aurora

The aurora is a ring of curtains of light around each magnetic pole. Look for it at night from a high latitude, or from orbit. The aurora also lights the ground, the clouds and the air below it. The switch at the top of the section sets the aurora on or off.

![The Aurora section](img/documentation/aurora.png){ width="300" loading=lazy }

### Light and Motion

- `Aurora Intensity` scales the light of the aurora. The value 1 is the real brightness.
- `Aurora Activity` is the geomagnetic activity as the Kp index. The value 0 is a quiet night with a faint, narrow ring. The value 9 is a great storm.
- `Aurora Speed` sets how fast the aurora moves when the timeline plays. The value 1 is real time. The value 0 gives a still aurora.
- `Aurora Light` sets how much the aurora lights the air, the clouds and the ground.

### Placement

- `Overhead` puts the ring in your sky at any place and any hour. This is the default. `Aurora Elevation` and `Aurora Rotation` set where it stands. The default values put it straight above you.
- `On Planet` puts the ring where the real aurora is. You see it from Scandinavia or Alaska. From most other places it is below the horizon.

### Curtain Shape

- `Fold Length (km)` is the length of one fold of a curtain. A shorter length gives a busier aurora.
- `Fold Swing (km)` is how far a fold moves a curtain to each side. The value 0 gives no folds.
- `Curl Size (km)` is the size of the swirls that roll the curtains into curls.
- `Curl Strength` sets how much the swirls move the curtains.

### Height Range

- `Bottom (km)` is the altitude of the lower edge of the aurora.
- `Top (km)` is the altitude where the highest layer fades out.

A change of `Bottom (km)` or `Top (km)` moves and scales all layers together.

### Layers

The aurora has three layers:

- `Green Curtain` is the green light of oxygen. It is the body of the curtains.
- `Red Top` is the red light of oxygen. It is high above the green light.
- `Violet Border` is the light of nitrogen. It shows as a violet edge below a curtain.

Each layer has its own `On | Off` switch and these controls:

- `Color` is the color of the layer.
- `Intensity` is the brightness of the layer against the green layer.
- `Position (%)` is where the lower border of the layer is, between `Bottom (km)` and `Top (km)`.
- `Fade (%)` is how far above its border the layer fades.

Change the color, the position or the switch of a layer to make an aurora of your own.

The Scientific layout shows the layers as a list and removes the word "Aurora" from the names of the controls. It adds `Base Altitude (km)` and `Scale Height (km)`, which set one layer in kilometres.

Read more on Wikipedia: [aurora](https://en.wikipedia.org/wiki/Aurora), [Kp index](https://en.wikipedia.org/wiki/K-index).



## Light Pollution

Light pollution is the glow of cities in the night air. It lights the sky and the bottom of the clouds.

![The Light Pollution section with Constant](img/documentation/light-pollution.png){ width="300" loading=lazy }

- `Off` gives no light pollution.
- `Constant` gives the same glow at all places.
- `City Map` makes the glow follow the `Night Lights` map of the [Ground](#ground). Thus real cities glow where they are.
- `Color` and `Intensity` set the tint and the strength of the glow.

`City Map` needs the `Night Lights` of the Ground. When they are off, the section shows the `Turn On Ground Emission` button.

In the Scientific layout the choices are a list. `Night Lights Map` and `Night Map (Hemisphere)` are two versions of `City Map`. `Night Map (Hemisphere)` gives the sharpest glow from the ground. `Gain` is the same value as `Intensity`.

Read more on Wikipedia: [light pollution](https://en.wikipedia.org/wiki/Light_pollution), [skyglow](https://en.wikipedia.org/wiki/Skyglow).



## Observer

This section sets where you are and how the sun, the moon and the planets get their places. `Manual | Earth` at the top of the section selects one of two modes.

### Manual { #artistic-mode }

In `Manual` you place the sun, the moon and the planets yourself. Use this mode when the picture is more important than the calendar.

![The Observer section in the Artistic layout](img/documentation/observer-manual.png){ width="300" style="vertical-align: top;" loading=lazy } ![The Observer section in the Scientific layout](img/documentation/observer-scientific.png){ width="300" style="vertical-align: top;" loading=lazy }

*Left: the Artistic layout. Right: the Scientific layout.*

- `Altitude` is the height of the observer above the sea. The `m` field and the `km` field are the same value. From a high altitude you see the sky become dark and the horizon become a curve.
- `World Scale` sets the size of the world in the scene. At `1:1,000` one Blender unit is one kilometre of the real world. Your own objects and lights do not change.
- `Scale Altitude` makes a change of `World Scale` change the `Altitude` too. Thus the scene keeps its height above the ground in Blender units: 2 m at `1:1` becomes 2 km at `1:1,000`. It is on by default.
- `North Offset` turns the full world around the vertical. This includes the sun, the moon, the stars, the cloud map and the ground. Use it when your model has its own direction for north.

### Earth { #earth-mode }

In `Earth` you give a real place, a date and a time. The add-on then calculates where the sun, the moon, the planets and the stars are.

![The Observer section with Earth and Advanced](img/documentation/observer-earth.png){ width="300" loading=lazy }

- The city button shows the name of the place. Click it to search the list of cities.
- The button next to it finds your location from your internet address. This needs an internet connection.
- `Time (hours)` is the time of the day. `D`, `M` and `Y` are the date.
- The clock button sets the current date and time.
- `Latitude` and `Longitude` *(Advanced)* set the place directly.
- The text field below them *(Advanced)* accepts coordinates that you copy from an online map.
- `UTC Offset` and `Daylight Saving` *(Advanced)* correct the time zone.
- `Altitude`, `World Scale`, `Scale Altitude` and `North Offset` are the same as in `Manual`.
- `Copy to Manual` keeps the current sky and changes the mode to `Manual`. The sun, the moon and the planets stay where they are, and you place them yourself from then on.

In the Artistic layout, `Simple | Advanced` below `Manual | Earth` shows or hides the *(Advanced)* controls.

The Scientific layout has a `Position` group. The group shows `Latitude`, `Longitude` and the coordinates field in the two modes. `Altitude (km)` and `Altitude (m)` are two rows there. In `Earth` it also shows the date, the local time, the UTC time, and the times of sunrise and sunset.



## Ground

The ground is the surface of the planet. The add-on renders it. `Off | Simple | Advanced` at the top of the section sets the ground on or off. With the ground off, the world has no bottom.

![The Ground section in the Artistic layout](img/documentation/ground.png){ width="300" style="vertical-align: top;" loading=lazy } ![The Ground section in the Scientific layout](img/documentation/ground-scientific.png){ width="300" style="vertical-align: top;" loading=lazy }

*Left: the Artistic layout. Right: the Scientific layout.*

!!! note "Physical brightness"
    The brightness of the ground is physical. Thus the ground is darker than a plain texture. To make it brighter, increase the exposure or the `Strength` of the image.

!!! note "With an ocean of Physical Open Waters"
    The ocean replaces the ground and its maps, and the water of the planet continues the ocean to the horizon. The `Altitude` in the [Observer](#observer) follows the height of the ocean, and you cannot edit it. Disable the ocean in renders to get the ground back.

- `Ground Rotation` turns the maps of the ground below the observer. The sky and the clouds do not turn.
- `Base Color` is one color for the full ground.
- `Roughness` sets how sharp the ground reflects the sun and the sky. The value 0 is a mirror. A high value gives a wide, soft shine.

### Ground with Advanced

- `Base Color` has the choices `Color`, `Image` and `Tiles`. `Image` is a color map of the full planet. `Tiles` reads a color map from a folder of tiles on your disk.
- `Strength` scales the image to a correct surface brightness. A satellite image is brighter than real ground, and a value near 0.5 is correct for it.
- `Roughness` has an `Image` button. It adds a slot for a roughness map.
- `Emission` is light that the full ground gives off by day and by night. It has a `Color`, a `Strength` and an `Image` button for a map.
- `Night Lights` are the lights of cities. They come on at dusk. The group has a slot for the map, a `Color` and a `Strength`. With a height map, the night lights do not show where the map has water.
- `Day / Night Fade` is the height of the sun at which the night lights start to show.
- `Day / Night Width` is how much lower the sun must go until the night lights are fully on.
- `Detail` breaks the light of the night map into streets and single lamps. The total light stays the same. The value 1 is the default. The value 0 shows the map only.
- `Displacement` is the height of the terrain. The choices are `None`, `Image` and `Tiles`. With a height map, mountains catch the light.

Earth maps come with the add-on. When you select `Image` or set `Night Lights` on, the slot gets one of these maps:

- the Blue Marble of NASA for the color
- the city lights of NASA for the night lights
- the terrain of NOAA for the height

You can use your own maps. The add-on does not replace an image that is already in a slot.

An image slot works as the image slots of Blender do. The download button next to a slot gets more maps from NASA: other months, higher resolutions, and older terrain data. A download needs the online access of Blender. A map that is already on your disk does not download again.

### Ground in the Scientific layout

In the Scientific layout the section has an `On | Off` switch, and all controls above show. The groups are `Planet`, `Ground`, `Emission`, `Night Lights`, `Height`, `Surface`, `Surface Grid`, `Water` and `Reflections`.

- `Ground`, `Emission`, `Night Lights`, `Surface Grid` and `Water` each have an `On | Off` switch. With `Ground` off and `Water` on, the planet is an ocean with no bottom.
- `Rotation` in the `Ground` group is the same value as `Ground Rotation`.
- `Base Color` is a list with the choices `Color`, `Image` and `Tiles`. `Brightness` is the name of `Strength`.
- `Height` is the name of `Displacement`. Its choices are `Flat`, `Image` and `Tiles`. `Flat` is the same as `None`: a smooth planet with the ground at 0 m.
- `Roughness` and the `Roughness Map` slot are in the `Surface` group.

The Scientific layout adds these controls:

- `Size` in the `Planet` group scales the Earth itself when the Observer is set to `Manual`. The value 1 is the real Earth.
- `Bounce Tint` *(with an image)* is the color of the light that the ground sends back into the sky and onto the clouds.
- `Specular` in the `Surface` group adds the shine of wet ground, ice or salt.
- `Terrain Range (m)` is the height of the terrain at the brightest value of the height map.
- `Zero Level (m)` is where sea level is in the height map. The NASA and NOAA maps fill in these two values.
- `Height Normals` makes the terrain show in the light. `Bicubic Sampling` makes a coarse map smooth. It is on by default.
- `Color Space` of a height map must stay on `Non-Color`.

### Surface Grid *(Scientific)*

The surface grid is a reference grid on the ground. It shows scale and position.

- `Type` selects the grid. `Local (metric)` has cells in metres around the scene. `Cube-Sphere` is for views from orbit. `Latitude / Longitude` is a true map grid in degrees.
- `Draw` selects how the grid meets the surface. `On Ground` goes below the water. `Over Everything` is on land and on water. `Chart Only` replaces the surface with a clean chart.
- `Cell` is the size of one cell, in metres or in degrees.
- `Ink` sets how strong the lines are.
- `Major`, `Major 2` and `Major 3` add up to three levels of stronger lines.
- `Geo-Anchored` locks the grid to the planet and not to the scene.

### Water *(Scientific)*

- `Level (m)` is where the water stands. With a height map, the sea is where the land is below this level. Increase the level to flood the coasts.
- `Base Color` is the color of deep water.
- `Roughness` is the roughness of the water surface. It spreads or tightens the reflection of the sun. The `Roughness Map` slot below it holds a roughness map.
- `Extinction (1/m)` sets how fast the light fades with depth, for red, green and blue. The default values are real. Increase all three for dirty water.
- `Shore Softness` is the width of the coast in pixels. The value 1 gives a sharp coast. A higher value gives a softer coast.

Without a height map, a `Level (m)` above the ground covers the full planet with water.

### Reflections *(Scientific)*

- `Atmosphere Reflection` gives more accurate reflections of the sky on water and on shiny ground. It costs one more render step.

Read more on Wikipedia: [albedo](https://en.wikipedia.org/wiki/Albedo), [heightmap](https://en.wikipedia.org/wiki/Heightmap).



## Objects

### Blend into Atmosphere { #blend-objects-into-atmosphere }

`Blend into Atmosphere` blends your 3D objects into the air. Objects that are far away get the same haze and light as the sky around them. This mode is experimental.

![The Objects section](img/documentation/objects.png){ width="300" loading=lazy }

- `Which Objects` selects the objects. `All` blends all objects. `Selected` blends only the objects that you add.
- `Add Selected` and `Remove Selected` *(`Selected`)* add the selected objects to the blend or remove them from it.

The mode works in EEVEE, in the Cycles viewport and in renders. The blend includes meshes, text, curves, metaballs and collection instances. It does not include instances of geometry nodes and of particles.

In Blender 5.3, the add-on has its own effect in the compositor, before your effects. If your effect starts with its own Render Layers node, it does not show the atmosphere on the objects. Use the image input of the effect instead.

The mode does not change the colors of your scene. The Color Management of Blender makes the picture, as it does with the mode off.

In the Scientific layout the switch is the `Blend Objects into Atmosphere` checkbox. The choices of `Objects` are `Auto` and `Manual`.



## Flight Path

This section draws the path of a spacecraft in the scene. An empty moves along the path. The date and the time of the add-on set its position. The switch at the top of the section sets the flight path on or off.

![The Flight Path section](img/documentation/flight-path.png){ width="300" loading=lazy }

- The first list loads a path that comes with the add-on. The paths are Artemis II, Cassini, the Earth flyby of Cassini, the ISS and Apollo 17.
- The file field holds your own path. The add-on reads CCSDS OEM files and files of two-line element sets (`.tle`).
- `Along Path` moves the date and the time of the scene from the start of the path to its end.

In the Scientific layout the controls are `Enable Flight Path`, `Bundled`, `OEM File` and `Along path`.

Read more on Wikipedia: [two-line element set](https://en.wikipedia.org/wiki/Two-line_element_set).



## Overlay

The overlay shows helpers on top of the 3D Viewport. A render does not show them.

![The Overlay section](img/documentation/overlay.png){ width="300" loading=lazy }

- `Compass` shows north, east, south and west on the horizon.
- `Labels` shows the names of the sky objects.
- `Outlines` shows the outlines of the sun, the moon and the planets. Set it off for a clean screenshot. You can still drag the handles.
- `Constellations` shows the lines of the constellations.
- `Motion Paths` *(Observer `Earth`)* shows the paths of the sun and the moon across the sky for the current day.
- `Analemma` *(Observer `Earth`)* shows the figure that the sun makes at the same clock time during a year.
- `Handle Size (px)` is the size of the handles of the sun and the moon.

The Scientific layout shows these switches as checkboxes. `Sky labels` is the name of `Labels`, and `Sun analemma` is the name of `Analemma`.

Read more on Wikipedia: [analemma](https://en.wikipedia.org/wiki/Analemma), [constellation](https://en.wikipedia.org/wiki/Constellation).



## Exposure & Color { #exposure }

This section sets how bright the picture is and how the add-on develops it.

![The Exposure & Color section in the Artistic layout](img/documentation/exposure.png){ width="300" style="vertical-align: top;" loading=lazy } ![The Exposure & Color section in the Scientific layout](img/documentation/exposure-scientific.png){ width="300" style="vertical-align: top;" loading=lazy }

*Left: the Artistic layout. Right: the Scientific layout.*

### Exposure

- `Manual | Auto` selects the exposure mode. In `Auto` the add-on measures the scene as a camera does, and `Exposure` shows the measured value.
- `Exposure` makes the picture brighter or darker, in stops. It changes the brightness of the sky, as the `Strength` of an HDRI does. The `Exposure` of the Color Management of Blender and your own lights stay as they are.
- `Compensation` *(`Auto`)* makes the measured exposure brighter or darker.
- `Day / Night Contrast` sets how far apart the add-on shows day and night. With the value 1, a daylight exposure gives a black night. A lower value makes the twilight and the night brighter. A new atmosphere has the value 0.1. The `Auto` mode does not use this value.

`Day / Night Contrast` works as an auto exposure does. The sky becomes brighter when the light of the sun and the moon decreases. The brightness of your own lights does not change.

The `Physical Camera` mode is in the Scientific layout. When a scene uses it, the Artistic layout shows the `Open in Scientific` button.

### White Balance { #white-balance-k }

- `Manual` shows a list of color temperatures, from `2000 K (Candlelight)` to `12000 K (Blue Shade)`. Select the entry that agrees with the light in your scene, and that light becomes neutral.
- `6500 K (Neutral / Off)` is the default. It makes no change and keeps the white balance of your scene.
- `Auto` takes the white point from the light of the sun, the sky and the moon on the scene. It follows the sun.

### Color Management

`View Transform` and `Look` are the settings of Blender itself. The panel shows them for convenience. They also work with [Blend into Atmosphere](#blend-objects-into-atmosphere).

### Exposure & Color in the Scientific layout

- `Mode` has the choices `Exposure`, `Physical Camera` and `Auto`. `Exposure` is the `Manual` mode of the Artistic layout.
- `Exposure (EV)` is the same value as `Exposure`.
- `Physical Camera` sets the exposure as a real camera does, with `Aperture`, `Shutter (s)`, `ISO` and `Bias (EV)`.
- `Meter` *(`Auto`)* selects what the add-on measures. `Sky` measures the atmosphere that the camera sees. `Viewport` measures what the Rendered viewport shows, with your objects and lights. `Incident` measures the light that falls on the scene.
- `Adaptation` *(`Auto`)* sets how much of a dark scene `Auto` makes brighter. With the value 1, midnight renders as bright as noon.
- `Adaptation Speed (s)` and `Full Above (EV100)` *(`Auto`)* set how fast and from which brightness `Auto` adapts.
- `Keep Scene Exposure` is on by default in a new scene. The add-on then changes the brightness of the sky, and it does not change the Color Management or your own lights. With the switch off, the add-on changes the `Exposure` of the Color Management and the brightness of your lights. A scene from a version before 4.0.1 keeps the switch off.
- `Range` *(`Keep Scene Exposure` off)* places the brightness range that the add-on stores. It does not change how bright the picture is.
- `Auto` next to `Range` *(`Keep Scene Exposure` off)* places the range from the brightest object in the render. Keep it on. With the range at the day end, a night sky is too faint to store.
- `Sun-Safe Placement` *(`Keep Scene Exposure` off)* keeps room for the reflections of the sun on your objects while the sun is up.
- The readout shows the exposure as an `EV100` value with a short description. It also shows the offset of the brightness range in stops.
- `White Balance` is one list. It has `Auto` and the color temperatures.

Read more on Wikipedia: [exposure value](https://en.wikipedia.org/wiki/Exposure_value), [color temperature](https://en.wikipedia.org/wiki/Color_temperature), [f-number](https://en.wikipedia.org/wiki/F-number), [shutter speed](https://en.wikipedia.org/wiki/Shutter_speed), [film speed (ISO)](https://en.wikipedia.org/wiki/Film_speed).



## Post Processing

This section adds bloom and glare to the picture. The two layouts have the same controls. `Bloom` and `Glare` each have an `On | Off` switch, and the two are off by default.

![The Post Processing section with Bloom and Glare on](img/documentation/post-processing.png){ width="300" loading=lazy }

- `Bloom` is a soft glow around bright areas. `Size` sets how wide it is.
- `Glare` has the shapes `Streaks`, `Star` and `Ghosts`.
- `Strength` is the brightness of the bloom or of the glare.
- `Threshold` is the brightness where the effect starts. The value 1 is white. With the default of 10, only the sun and very bright reflections make bloom and glare. The threshold follows the exposure.
- `Limit` is the maximum brightness that makes the effect. A high value gives the sun a stronger effect.
- `Tint` and `Saturation` set the color.
- `Streaks` and `Angle` *(`Streaks`)* set the number and the rotation of the streaks.
- `Diagonal` *(`Star`)* turns the star by 45 degrees.
- `Length` and `Fade` *(`Streaks`, `Star`)* set how far the light goes. `Ghosts` *(`Ghosts`)* sets the number of ghosts.
- `Color Shift` *(`Streaks`, `Ghosts`)* separates the colors, as a lens does.

The add-on uses the compositor of Blender. Your own nodes stay as they are.



## Quality

*(Scientific.)* This section sets the balance between quality and speed. The settings are in groups.

![The Quality section of the Scientific layout](img/documentation/quality.png){ width="300" loading=lazy }

The add-on renders the sky that the camera sees at the size that it has on the screen. A lighter version of the full sky lights your objects and shows in their reflections. This page calls it the lighting sky.

!!! tip "Use EEVEE for a scene that has only the sky"
    The add-on draws the sky itself in EEVEE and in Cycles. If your scene has no 3D objects and you do not need path tracing, we recommend EEVEE. EEVEE renders the sky faster than Cycles. A panoramic camera is the exception, because only Cycles has panoramic cameras.

### Sky

- `Rectangle Renderer` renders the sky that the camera sees at the full resolution of the screen. It is on by default.
- `Resolution` *(`Rectangle Renderer` on)* is the resolution of the soft haze of the air, from `1x` to `0.25x`. The stars, the sun, the moon and the ground always render at full resolution.
- `Sky Texture` *(`Rectangle Renderer` off)* is the resolution of the panorama image of the sky, from `512 × 256` to `8192 × 4096`.
- `Sun Disc` *(`Rectangle Renderer` off)* shows the sun disc to the camera. The light on your objects does not change. It is on by default.

With `Rectangle Renderer` off, the sky is one panorama image. The panorama has full quality, and it shows the air, the clouds, the moon, the stars, the planets and the ground. The `Jitter` switches and the samples apply to the panorama too. For a round sun disc, set `Sky Texture` to `4096 × 2048` or more.

### Samples

- `Viewport` is the number of samples that the sky of the viewport adds together, from `Off` to `128x`. More samples give a smoother picture and take longer.
- `Render` is the same for final renders and for animation frames.

The counter at the top left of the viewport shows the samples, for example `Sample 16/16`.

### Atmosphere

- `Jitter` gives the samples of the air random positions. On gives a small noise that the samples remove. Off gives no noise, but bands can show.
- `Reprojection Warp` moves the picture of the air with the camera between updates. It can smear in a fast camera move. It is off by default.

### Clouds

The settings of this group apply only when the [Clouds](#clouds) are on.

- `Base Step (m)` is the step size of the cloud render at the camera. A larger step is faster and shows less detail.
- `Step Growth` increases the step size with the distance. A larger value is faster and shows less detail far away.
- `Max Step (m)` is the maximum step size.
- `Light Samples` is the number of samples toward the sun for the shadows in the clouds. More samples give smoother shadows.
- `Min Density` is the density below which the add-on reads a cloud sample as empty. A higher value is faster.
- `Jitter` gives the samples of the clouds random positions. On gives a small noise that the samples remove. Off gives no noise, but bands can show.
- `Progressive Update` calculates one cloud pixel in nine on each update of the viewport. It is faster, but the clouds are soft for a moment after a change. It applies to the viewport only.
- `History Rule` selects when `Progressive Update` keeps old cloud pixels. It is a test setting.
- `2D Far Clouds` draws the clouds that are far from the camera as flat layers. It is faster in a view from orbit.

### Cloud Shadows

The settings of this group apply only when the [Clouds](#clouds) are on.

- `Shadow Volume` gives smoother cloud shadows and sun shafts from a shadow volume around the camera.
- `Shadows in Atmosphere` lets the clouds shade the air. This gives sun shafts through the gaps.
- `Godrays` scales how much the clouds shade the air. The value 1 is the real value. The value 0 gives no sun shafts.
- `Shadows on Ground` selects the quality of the cloud shadows on the ground. `Full Density (Reference)` is the best and the slowest. `Fast (Shadow Volume)` is the fastest and gives softer shadows.
- `Shadows on Objects` lets the clouds cast sun shadows on the objects of your scene. It is off by default.
- `Range` *(`Shadows on Objects`)* is the radius of these shadows around the camera. A larger radius shows less detail.
- `Contrast` *(`Shadows on Objects`)* makes these shadows harder. The value 0 is the real value.
- `Shadows Only` hides the clouds and keeps their shadows and their sun shafts. It is faster.

### Object Shadows

The meshes of your scene can cast sun shadows on the ground of the add-on, on the sun shafts and on the clouds. The `On | Off` switch of the group sets these shadows on or off.

- `Objects` selects the meshes that cast the shadows.
- `All Objects` is the default. It uses all visible meshes. It is slow in a scene with thousands of meshes.
- `Collection` uses only the meshes of the collection that you select. With no collection selected, there are no object shadows.
- `Exclude` uses all visible meshes, but not the meshes of the collection that you select.
- `Shadows on Clouds` lets the same meshes cast shadows on the clouds.

### Scene Lights

The Point lights and the Spot lights of Blender can light the ground of the add-on and the air. These lights cast no shadows there. The `On | Off` switch of the group sets this on or off.

- `Lights` selects the lights: `All Lights`, or the lights of one `Collection`.
- `Samples` makes the glow of the lights in the haze smoother. More samples are slower.
- `Light on Clouds` lets the lights light the clouds too.

### Reflections

This group sets the lighting sky. The `On | Off` switch of the group sets its updates on or off. With the switch off, the reflections and the light on your objects stay as they are.

- `Resolution` is the resolution of the lighting sky.
- `Reflect Clouds` puts the clouds in the lighting sky. Off is faster, and the reflections then have no clouds.
- `Fast Sky & Clouds` makes the lighting sky faster. The lighting sky then uses half of the steps, and it does not show the glow of your lamps or the shadows of your objects in the air. It is on by default. The sky that the camera sees does not change.
- `Update` selects when the lighting sky follows a change of the sky. `After Change` updates approximately one time each second during a change, and one time at the end. It is the default. `Immediate` updates at each change, and the viewport is slower during the change.

### File

- `Keep Sky Images` stores the sky images in the .blend file. The file is larger. It is off by default, and the add-on calculates the sky again when the file opens. Set it on for a computer that renders the file and has no graphics processor.

### Renders from scripts and from the command line

- On Windows and Linux, add `--gpu-backend vulkan` to the command of a render.
- Before a script bakes objects, call `bpy.ops.render.pa2_update_sky()`. The bake button of Blender does not need this.
- If the add-on cannot make the sky of a frame, the sky of that frame is black. The console shows the number of the frame.

### Profiler

`Profiler` is an `On | Off` switch. When it is on, a table shows the time of each step of a sky update. The table shows a new measurement each two seconds.
