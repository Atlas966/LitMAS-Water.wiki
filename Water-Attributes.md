## Controlling basic water appearance and color
### Water Color
- Master color control, overrides individual color control, such as foam color or post process color

### Depth Masked Refraction
- Mask out ring around objects in front of water surface

### Distortion Modes
- None | Used for Quest, if you plan to make water for Quest, set **Distortion Mode** to **None**
- Regular | Use this for most cases
- Chromatic Aberration | More costly than regular, but provides realistic Chromatic Aberration for water surface

### Disable SSR
- Only disable SSR on large water planes. SSR on large transparent surfaces is costly, and, the SSR will lag behind where it truly is in game

### BRDF Lut
- Customize how light is reflected off the water surface. This effect can make your water look strange if not used in proper scenario