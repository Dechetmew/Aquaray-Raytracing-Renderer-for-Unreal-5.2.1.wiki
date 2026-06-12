# Renderer Effects

## Ambient Occlusion
- Traces 5 Short Rays in Semi-Random directions around Sample Position to Create a Very Rough Ambient Occlusion effect based on Average Distances. Doesnt look very nice but its better than Nothing

## Reflected Direct Lighting
- Supported in all Lit Shading Models
- Traces Along Reflection Vector Assuming Light Vector as Incident Vector, If Hit Surface is Reflective, It then checks for Occlusion from the New Position back to the Light Source. If Clear it will calculate Additional Light Contribution by this Path `Sample Position -> Mirror -> Light Source`

## Glare
- Supported in all Lit Shading Models
- Performs a dot() comparison to Figure out how close is the Ray Direction towards the Light. If it is within a Configurable range it will Force a Bright Glare Pixel. It used to Increase the Area of Bright Pixels so Glare from Reflective/Refractive Surfaces is visible from Longer Distances and Interact Better with the Bloom Shader

## Fog
- A Simple "Post Process" Effect Emulating Height Fog, Based on Accumulated Distance. Can have Slight Rendering Issues