# Water Attributes
### Control important aspect of water visuals, such as main water color, distortion modes, and more
** **

## Settings:

## Water Color
- Master color control, overrides individual color control, such as foam color or post process color

## Specular
- Smoothness | Should stay at `~0.95 - 1`, water is not a dull looking surface
- Reflectivity | How bright SSR and cubemaps appear on water surface. Keep relatively low, at `~0.25 - 0.5`

## Depth Masked Refraction
- Mask out ring around objects in front of water surface

## Distortion Modes
- **None** | Used for Quest, if you plan to make water for Quest, set **Distortion Mode** to **None**
- **Regular** | Use this for most cases
- **Chromatic Aberration** | More costly than regular, but provides realistic Chromatic Aberration for water surface

## Disable SSR
- Only disable SSR on large water planes. SSR on large transparent surfaces is costly, and, the SSR will lag behind where it truly is in game

## BRDF Lut
- Customize how light is reflected off the water surface. This effect can make your water look strange if not used in proper scenario