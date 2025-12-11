# Waves
## Control the appearance of 3D waves on the water surface
** **

## Wave Modes:
### Gerstner | Waves that resemble the larger waves of an ocean
- **Number of Waves** | Adjust the number of waves in the waves calculation, leaving at `8` works fine
- **Amplitude** | How intense wave sway is, keep relatively low at `~1 - 2`
- **Steepness** | How high waves are, around `~3-4` is ideal, however for larger bodies of water, a larger value may be needed
- **Wavelength** | How long individual waves are, adjust value to suit the situation
** **

### 3D Texture | Derive waves from a 3D texture
- **3D Texture** | 3D texture waves are derived from, use included example one to get started
- **Tiling** | How many 3D texture waves there across water surface
- **Wave Height** | Height of 3D texture waves, higher the value the more pointy the waves become, keep relatively low, `~1-3`
** ** 

### Gerstner and 3D Texture | Gerstner and 3D Texture waves combined
- Settings for both previously explained above
** ** 

### Noise | Waves derived from procedural noise texture

## Dynamic Ripple Waves | Waves derived from the Dynamic Ripples render texture
- **Wave Height** | Height of dynamic ripple waves, since they are just ripples, this should remain low, `~0.2 - 0.4`