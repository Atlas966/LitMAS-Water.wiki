# Water Attributes

<img width="1000" height="600" alt="WaterAttributes" src="https://github.com/user-attachments/assets/d785d9df-a470-45f2-b761-e136c7a570b5" />


## Control important aspect of water visuals, such as main water color, distortion modes, and more
** **

## Settings
### Color
- **Water Color** | Master color control, overrides individual color control, such as foam color or post process color
** **

### Specular
- **Smoothness** | Should stay at `~0.95 - 1`, water is not a dull looking surface
- **Reflectivity** | How bright SSR and cubemaps appear on water surface. Keep relatively low, at `~0.25 - 0.5`
** **

### Soft Intersection
- **Enable Soft Intersection Toggle** | Enables soft intersection between water surface and objects penetrating the water surface, high recommended to enable this
- **Soft Intersection Intensity** | Changes how soft the fade is between water surface and penetrating geometry, keep around `~0.2 - 0.4`
<img width="1000" height="600" alt="SoftIntersection" src="https://github.com/user-attachments/assets/562f6636-64c0-4c34-a08a-af5976a83c53" />

- **⚠️Warning regarding waves⚠️** | Keeping this setting enabled when any type of wave is enabled will result in an offset from where the soft intersection is displayed on the water surface, and where it actually is. So, if waves are enabled, it is highly recommended to disable soft intersection.
** **

### Depth Masked Refraction
- **Toggle** | Mask out ring around objects in front of water surface
<img width="1000" height="600" alt="DMR" src="https://github.com/user-attachments/assets/3ad77bec-83fd-4810-b7c7-b69b9b5ebde7" />

** **

### Distortion Modes
- **None** | Used for Quest, if you plan to make water for Quest, set **Distortion Mode** to **None**
- **Regular** | Use this for most cases
- **Chromatic Aberration** | More costly than regular, but provides realistic Chromatic Aberration for water surface
<img width="1000" height="600" alt="ChromaticAberration" src="https://github.com/user-attachments/assets/069e47e4-a740-411a-a6bc-a4e98e4d9471" />

** **


### Disable SSR
- **Toggle** | Only disable SSR on large water planes. SSR on large transparent surfaces is costly, and, the SSR will lag behind where it truly is in game
** **

### BRDF Lut
- **Enable BRDF Map Toggle** | Enabled changing how light is reflected off the water surface. This effect can make your water look strange if not used in proper scenario
- **BRDF Ramp** | Ramp used for BRDF lighting, try out the two included BRDF ramps at `LitMAS Water/Assets/Textures/Other/BRDF Ramps`
** **