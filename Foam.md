# Water Attributes

<img width="1000" height="600" alt="Foam" src="https://github.com/user-attachments/assets/e434257f-0d43-4783-bdbf-6b1744039c1e" />


## Control foam across the water surface
** **

## Settings
- **Enable Foam Toggle** | Enable Foam on water surface
- **Foam Texture** | Use your own foam texture, or use the examples provided in `LitMAS Water/Assets/Textures/Foam`. Ideally, the assigned foam texture has alpha, however if it doesn't it is still useable
- **Foam Tiling** | Keep relatively high, at `~25 - 25`, change to suit preference
- **Foam Color** | Color of foam, do not increase HDR intensity to make foam more visible, instead adjust `Foam Strength` and `Foam Alpha` sliders
- **Foam Speed X** | Speed of foam scrolling on X axis, `~0.01 - 0.25`, keep relatively low
- **Foam Speed Y** | Speed of foam scrolling on Y axis ,`~0.01 - 0.25`, keep relatively low
** **

## Foam Strength
How much foam appears across water surface, `~0.5 - 2`
<img width="1000" height="600" alt="FoamStrenght" src="https://github.com/user-attachments/assets/0c83fc45-f39c-453d-a1c6-31e1d7c6473f" />

** **

## Foam Alpha
How much foam alpha is subtracted from the final appearance, keep relatively low, `~1.5 - 3`
<img width="1000" height="600" alt="FoamAlpha" src="https://github.com/user-attachments/assets/c31b463c-8282-48a0-ae2d-4a21125a4488" />

** **

## Distorted UV Influence
How much Distorted UV's change the foam UV's. Keep around `~8 - 10`. Distorted UV's must be enabled for this to work
<img width="1000" height="600" alt="FoamDistortInfluence" src="https://github.com/user-attachments/assets/ecd1dffe-90b5-4418-b6e7-8fb0c7545130" />

** **

## Foam Parallax
- **Enable Foam Parallax Toggle** | Enables parallax on foam
  - **Foam Parallax Scale** | Depth of parallax effect on foam, parallax is intended to be extremely subtle, as such keep it around `~0.15 - 0.3`
<img width="1000" height="600" alt="FoamParallax" src="https://github.com/user-attachments/assets/712eadbf-4a2c-4086-a0b6-268f27eb4e49" />


** **

## Foam Distortion
- **Enable Foam Distortion** | Distorts foam for interesting visuals. Keep around `~0.05 - 0.2` Likely, foam will become invisible after enabled, to fix this, increase HDR intensity on `Foam Color`
  - **Foam Distortion** | How much foam gets distorted, adjust to preference, however `~0.035 - 0.075` is good 
<img width="1000" height="600" alt="FoamDistortion" src="https://github.com/user-attachments/assets/f796b68d-d7f0-4e19-9ef6-c43cd03838d2" />


** **