# Waves

<img width="1000" height="600" alt="Waves" src="https://github.com/user-attachments/assets/01af0d33-f131-47ec-80a1-21b043760633" />


## Control the appearance of 3D waves on the water surface
** **

## Wave Modes:
### Gerstner
Waves that resemble the larger waves of an ocean
- **Number of Waves** | Adjust the number of waves in the waves calculation, leaving at `8` works fine
- **Steepness** | Height of individual waves, `~10 - 15` works best
- **Wavelength** | Size of individual waves, value largely depends on water volume size, starting around `3.5` is recommended
- **Amplitude** | Linear size of each wave, keep relatively low at `~0.05 - 0.1`
- **Speed** | Value depends on preference, starting around `1 - 3` works well

<img width="1000" height="600" alt="WavesGerstenr" src="https://github.com/user-attachments/assets/2ad7c810-f79f-419d-8e0f-388ca01a7b36" />


** **

### 3D Texture
Derive waves from a 3D texture
- **Displacement 3D Texture** | 3D texture waves are derived from, use included example one to get started
- **Displacement Tiling** | How many 3D texture waves there across water surface, value largely depends on preference and water volume size
- **Wave Speed** | Value depends on preference, starting around `.5 - 1` works well
- **Wave Height** | Height of 3D texture waves, higher the value the more pointy the waves become, keep relatively low, `~0.25 - 75`

<img width="1000" height="600" alt="Waves3DTexture" src="https://github.com/user-attachments/assets/ff8d7753-3c2e-4f7a-9e31-64705141e3ec" />


** ** 

### Gerstner + 3D Texture
Gerstner and 3D Texture waves combined
- Settings for both previously explained above

<img width="1000" height="600" alt="Gerstner+3DTexture" src="https://github.com/user-attachments/assets/f200e4d3-e196-401c-9c0c-fa3962a2ab80" />


** ** 

### Noise
Waves derived from procedural noise texture
- **Noise Waves Speed** | Value depends on preference, starting around `~0.075 - 0.25` works well
- **Noise Waves Scale** | Value depends on water volume size, starting at `10`
- **Noise Waves Height** | Value (once again) depends on water volume size and preference, starting around `2 - 8` works well
- **Noise Waves Direction** | Direction noise waves flow in, manual adjustment is required to suit your preference

<img width="1000" height="600" alt="WavesNoise" src="https://github.com/user-attachments/assets/823032ac-42ca-46bf-9578-07741cbf9750" />


** **

### Dynamic Ripple Waves
Waves derived from the Dynamic Ripples render texture
- **Dynamic Ripple Wave Height** | Height of dynamic ripple waves, since they are just ripples, this should remain low, `~0.275 - 0.4`
- Water plane notice | Dynamic Ripple Waves need a high-poly water plane to properly show up without being pointy, click `Assign High Poly Water Plane` to automatically assign a high-poly plane to your water volume

<img width="1000" height="600" alt="WavesDynamicRipples" src="https://github.com/user-attachments/assets/ea1b9c4d-3265-47b3-93ee-3d4eea41d9a8" />

** **