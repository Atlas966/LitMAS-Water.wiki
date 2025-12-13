# Tools

<img width="1000" height="600" alt="Tools" src="https://github.com/user-attachments/assets/be6902b6-7a05-4669-b1bd-a62c7615782c" />


## Included tools in LitMAS Water 3
** **

## Flowmap Painter
<img width="1000" height="600" alt="ToolFlowmapPaiinter" src="https://github.com/user-attachments/assets/cc075e10-6fce-4c04-9c9b-c1d82aa356b9" />

## Guide flow of water with the Flowmap Painter Tool

## Flowmap Painter Guide
To begin, click "Open Flowmap Painter Tool" in the Flowmap UV's section on your material, or, open it manually. Located in `AtlasUtils/LitMAS Water/Flowmap Painter`. Then, select your LitMAS Water Volume. Change `Preview Mode` to "Direct Preview" if you want to see the raw flowmap being painted. Otherwise leave it on "LitMAS Water". `Flowmap Texture Size` should be left at 512. Click `Start Painting`.

<img width="1000" height="290" alt="ToolFlowmapStartPainting" src="https://github.com/user-attachments/assets/8737df97-6e4f-4f07-9b5c-fbfa6883e223" />

Hover your mouse over the water surface, the yellow ring gizmo is where you are painting the flow. Hold left mouse button, and drag in the direction you want the water to flow in. The real time preview direction does not reflect the final flow, after pressing `Save To Texture` button and saving the texture, the flow will be corrected to flow in the proper direction you were dragging your mouse in.

<img width="1000" height="600" alt="ToolFlowmapUsage" src="https://github.com/user-attachments/assets/6d7ad30c-95fb-42f2-adb4-7168dd4879ba" />


## Painting Controls
- **Brush Size** | Adjust brush size for more granular control of water flow
- **Opacity** | Intensity of painted flow
- **Brush types** | 4 brushes, each with increasing falloff. Choose which brush has the falloff you are looking for
- **Reset Button** | Reset painted flowmap 
- **Save To Texture** | Saves painted flowmap to a texture and automatically marks it as a normal map. This also fixes the flow direction
** **

## Alpha Mask Painter
<img width="1000" height="600" alt="ToolAlphaMaskPainter" src="https://github.com/user-attachments/assets/2f1fca40-6e30-4e26-8089-c2d6febac216" />

## Paint holes in water surface to effectively mask it out

## Alpha Mask Painter Guide
To begin, click "Open Alpha Mask Painter Tool" in the Flowmap UV's section on your material, or, open it manually. Located in `AtlasUtils/LitMAS Water/Flowmap Painter`. Then, select your LitMAS Water Volume. Change `Preview Mode` to "Direct Preview" if you want to see the raw flowmap being painted. Otherwise leave it on "LitMAS Water". `Flowmap Texture Size` should be left at 512. Click `Start Painting`.

<img width="1000" height="250" alt="ToolAlphaMaskPainterStart" src="https://github.com/user-attachments/assets/90229d04-1090-4879-b742-2ef40fd51223" />

Hover your mouse over the water surface, the yellow ring gizmo is where you are painting away the water. Hold left mouse button, and drag to remove water. 

## Alpha Masking Controls
- **Brush Size** | Adjust brush size for more granular control of water alpha mask
- **Opacity** | Opacity of alpha mask, change to make water more or less transparent in certain areas
- **Brush types** | 4 brushes, each with increasing falloff. Choose which brush has the falloff you are looking for
- **Reset Button** | Reset painted alpha mask
- **Save To Texture** | Saves painted alpha mask to a texture and automatically assigns it to `Alpha Mask Slot`
** **