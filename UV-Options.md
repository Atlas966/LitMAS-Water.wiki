# UV Options

<img width="1000" height="600" alt="UV Options" src="https://github.com/user-attachments/assets/e7a5487d-e6b2-43ba-b89b-e1c4bb630342" />


## Control the flow of water with flowmapping, or distort UV's with UV distortion
** **

## Flowmapping
<img width="1000" height="600" alt="UV Flowmapping" src="https://github.com/user-attachments/assets/416894f6-2bba-4042-8d5c-d021537efa23" />

## Control the flow of water with flowmapping

## Flowmap UV's
- **Enable Flowmapped UV's Toggle** | Enable flowmap UV's to contribute to water UV's
- **Flowmap** | Highly recommended to use flowmap textures that are created by the LitMAS Water Flowmap Painter. Flowmaps used for LitMAS Water 3 must be set to be a Normal Map. Regular flowmaps are untested
- **Flowmap Strength** | How much of an influence the flowmap has on water UV's, keep around `~0.25 - 0.4`
- **Flowmap Speed** | Speed of flow, if you find the water flows backwards, make the speed negative. Value depends on situation
- **Debug View Toggle** | Enables debug view, where the raw flowmap texture is displayed on the water surface
  - **Debug Contrast** | Contrast and visibility of debug view
<img width="1000" height="600" alt="UVFlowmapDebug" src="https://github.com/user-attachments/assets/9caad22e-82c8-4c03-a19a-06024d359603" />

## Flowmap Painter Tool
- Refer to [Flowmap Painter Guide](https://github.com/Atlas966/LitMAS-Water/wiki/Tools#flowmap-painter) to learn how to create flowmaps
** **

## Distorted UV's
<img width="1000" height="600" alt="UV Distorted" src="https://github.com/user-attachments/assets/8a4e8c7b-e1c4-455a-b5ca-462f2db11449" />

## Distort the UV's of water surface for interesting visuals

## Distorted UV Controls
- **Distortion** | Texture that will distort water surface, this texture can be anything, however something that resembles a noise pattern works best. Use included Wavey Distortion texture at `LitMAS Water/Assets/Textures/Other/Wavey Distortion.png` for simulated waves across water surface
- **Enable Anti-Tile UV Distortion** | Applies anti tiling to `Distortion` texture
- **Distort Overlay Intensity** | How much of an influence the distorted UV's have on water UV's, keep relatively low, around `~0.1 - 0.25`
- **Distortion Speed X** | Speed of distortion scrolling on X axis, ~0.001 - 0.1, keep relatively low
- **Distortion Speed Y** | Speed of distortion scrolling on Y axis, ~0.001 - 0.1, keep relatively low
- **Distortion Tiling** | Controls tiling of distortion
** **