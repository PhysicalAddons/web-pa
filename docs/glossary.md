# Glossary

This page explains the technical terms of the panel with pictures. Each picture is a render from the add-on. In each pair, only the named setting is different.

The [Documentation](documentation.md) page describes each control.

- [Rayleigh scattering](#rayleigh-scattering)
- [Aerosols and turbidity](#aerosols-and-turbidity)
- [Ozone](#ozone)
- [Multiple scattering](#multiple-scattering)
- [Scale height](#scale-height)
- [Airglow](#airglow)
- [Aurora](#aurora)
- [Light pollution](#light-pollution)
- [Exposure value](#exposure-value)
- [Color temperature](#color-temperature)
- [Day / Night Contrast](#day-night-contrast)



## Rayleigh scattering

The molecules of the air scatter the sunlight. They scatter blue light much more than red light. This is why the sky is blue by day, and why the sun is red when it is low. Without this scattering the sky is black, and only the haze near the sun shows.

![The sky with Rayleigh off](img/glossary/rayleigh-off.jpg){ width="340" loading=lazy } ![The sky with Rayleigh on](img/glossary/rayleigh-on.jpg){ width="340" loading=lazy }

*Left: the air set to `Off`. Right: the air set to `Realistic`. The sun is 20° high, outside the left edge.*

The control is the `Air` group of [Atmosphere](documentation.md#atmosphere). In the Scientific layout its name is `Rayleigh`. Read more on Wikipedia: [Rayleigh scattering](https://en.wikipedia.org/wiki/Rayleigh_scattering).



## Aerosols and turbidity

Aerosols are small particles in the air: dust, smoke, salt and water drops. They make the haze. Haze scatters all colors almost equally, and mostly forward. Thus it makes a white glow around the sun and a pale horizon. Turbidity is the quantity of haze.

![A sunset with little haze](img/glossary/aerosol-low.jpg){ width="340" loading=lazy } ![A sunset with much haze](img/glossary/aerosol-high.jpg){ width="340" loading=lazy }

*Left: a `Density` of 0.05. Right: a `Density` of 2. The sun is 8° high.*

The control is `Density` in the `Aerosols` group of [Atmosphere](documentation.md#atmosphere). In the Scientific layout its name is `Turbidity`. Read more on Wikipedia: [aerosol](https://en.wikipedia.org/wiki/Aerosol).



## Ozone

Ozone is a gas high in the atmosphere. It does not scatter light. It absorbs orange and yellow light, and blue light goes through. You see its effect most at twilight, when the light has a long path through the ozone layer. Ozone is the reason for the deep blue sky after sunset.

![Twilight with no ozone](img/glossary/ozone-off.jpg){ width="340" loading=lazy } ![Twilight with ozone](img/glossary/ozone-on.jpg){ width="340" loading=lazy }

*Left: `Ozone` off. Right: `Ozone` on. The sun is 4° below the horizon.*

The control is in [Atmosphere](documentation.md#atmosphere). Read more on Wikipedia: [ozone layer](https://en.wikipedia.org/wiki/Ozone_layer).



## Multiple scattering

Light that the air scatters one time can hit the air again and scatter a second and a third time. This light fills the parts of the sky that the sun does not light directly. Without it, the sky away from a low sun is too dark and has the wrong color.

![The sky with single scattering only](img/glossary/ms-off.jpg){ width="340" loading=lazy } ![The sky with multiple scattering](img/glossary/ms-on.jpg){ width="340" loading=lazy }

*Left: `Multiple Scattering` off. Right: `Multiple Scattering` on. The sun is 2° high, behind the camera.*

The control is in the Scientific layout of [Atmosphere](documentation.md#atmosphere-in-the-scientific-layout). Keep it on for a correct sky.



## Scale height

The air becomes thinner with height. The scale height tells how fast: at this height, approximately one third of the density is left. A small scale height gives a thin layer of air close to the ground. A large scale height gives a thick layer that goes far up. The air of the Earth has a scale height of approximately 8.5 km.

![The edge of the planet with a small scale height](img/glossary/scale-height-low.jpg){ width="340" loading=lazy } ![The edge of the planet with a large scale height](img/glossary/scale-height-high.jpg){ width="340" loading=lazy }

*Left: `Scale Height (km)` 4. Right: `Scale Height (km)` 16. The camera is 120 km above the ground.*

The control shows in [Atmosphere](documentation.md#atmosphere) when the air is set to `Artistic`. Read more on Wikipedia: [scale height](https://en.wikipedia.org/wiki/Scale_height).



## Airglow

The upper air gives off a weak light of its own at night. By day, the sunlight gives energy to the atoms. At night, the atoms release this energy as light. From orbit, you see airglow as thin colored bands above the edge of the planet.

![The night side of the planet from orbit with no airglow](img/glossary/airglow-off.jpg){ width="340" loading=lazy } ![The night side of the planet from orbit with airglow](img/glossary/airglow-on.jpg){ width="340" loading=lazy }

*Left: `Airglow` off. Right: `Airglow` on. The camera is 400 km above the night side.*

The controls are in [Airglow](documentation.md#airglow). Read more on Wikipedia: [airglow](https://en.wikipedia.org/wiki/Airglow).



## Aurora

Particles from the sun follow the magnetic field of the planet and hit the upper air near the poles. The air then glows in curtains of green, red and violet light. The curtains start at approximately 100 km and can go up some hundred kilometers.

![A night sky with no aurora](img/glossary/aurora-off.jpg){ width="340" loading=lazy } ![A night sky with an aurora](img/glossary/aurora-on.jpg){ width="340" loading=lazy }

*Left: `Aurora` off. Right: `Aurora` on, with the default values.*

The controls are in [Aurora](documentation.md#aurora). Read more on Wikipedia: [aurora](https://en.wikipedia.org/wiki/Aurora).



## Light pollution

The lights of cities shine up into the air, and the air scatters this light. The result is a glow that is brightest near the horizon. The glow hides the faint stars.

![A night sky with no light pollution](img/glossary/light-pollution-off.jpg){ width="340" loading=lazy } ![A night sky with light pollution](img/glossary/light-pollution-on.jpg){ width="340" loading=lazy }

*Left: `Off`. Right: `Constant` with an `Intensity` of 0.05.*

The controls are in [Light Pollution](documentation.md#light-pollution). Read more on Wikipedia: [light pollution](https://en.wikipedia.org/wiki/Light_pollution).



## Exposure value

The exposure sets how bright the picture is. Photographers count it in stops, or EV. One stop more makes the picture two times as bright. One stop less makes it half as bright.

![The sky two stops darker](img/glossary/ev-minus-2.jpg){ width="225" loading=lazy } ![The sky at the default exposure](img/glossary/ev-0.jpg){ width="225" loading=lazy } ![The sky two stops brighter](img/glossary/ev-plus-2.jpg){ width="225" loading=lazy }

*From left to right: `Exposure` −2, 0 and +2.*

The control is in [Exposure & Color](documentation.md#exposure). Read more on Wikipedia: [exposure value](https://en.wikipedia.org/wiki/Exposure_value).



## Color temperature

The color of a light source has a temperature in kelvin. A low value is a warm, orange light, such as a candle. A high value is a cool, blue light, such as a clear sky. The white balance tells the camera which light must show as white. When you set a lower value than the real light, the picture becomes bluer.

![The sky with a white balance of 4000 K](img/glossary/wb-4000.jpg){ width="340" loading=lazy } ![The sky with a white balance of 6500 K](img/glossary/wb-6500.jpg){ width="340" loading=lazy }

*Left: `White Balance` 4000 K. Right: 6500 K, which is neutral.*

The control is in [Exposure & Color](documentation.md#white-balance-k). Read more on Wikipedia: [color temperature](https://en.wikipedia.org/wiki/Color_temperature).



## Day / Night Contrast

A real night is millions of times darker than a real day. At one exposure, a picture cannot show the two. `Day / Night Contrast` makes this difference smaller. With the value 1, the difference is real, and twilight is black at a daylight exposure. With a low value, twilight and night stay visible, as with the automatic exposure of a camera.

![Twilight with a contrast of 0.1](img/glossary/contrast-01.jpg){ width="340" loading=lazy } ![Twilight with a contrast of 1](img/glossary/contrast-1.jpg){ width="340" loading=lazy }

*Left: `Day / Night Contrast` 0.1, the default. Right: 1. The sun is 3° below the horizon, and `Exposure` is 0 in the two pictures.*

The control is in [Exposure & Color](documentation.md#exposure).
