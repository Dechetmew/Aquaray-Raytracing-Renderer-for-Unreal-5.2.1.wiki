# Creating Materials
- Materials In Aquaray Work Differently than Standard Unreal Engine Rendering<br>
- Currently only Shading Models and Features present here Are Supported. More to come in the Future<br>
- You can see examples of these Materials in The Sample Project

## Dielectric
How to Get:<br>
- Shading Model: Default Lit
- Blend Mode: Opaque
- Set Roughness to 1
- Set Metallic to 0

### Usable Material Pins:
- Base Color
- Specular
- Emissive Color
- Normal
- World Position Offset

Supports: Direct Lighting, Ambient Occlusion<br>
Raypath: Terminates when Hitting this Material<br>

## Dielectric Mirror
How to Get:<br>
- Shading Model: Default Lit
- Blend Mode: Opaque
- Set Roughness to 0
- Set Metallic to 0

### Usable Material Pins:
- Base Color
- Emissive Color
- Normal
- World Position Offset

Supports: Direct Lighting, Reflection, Glare<br>
Raypath: Continues by Reflection<br>

## Metallic Mirror
How to Get:<br>
- Shading Model: Default Lit
- Blend Mode: Opaque
- Set Roughness to 0
- Set Metallic to 1

### Usable Material Pins:
- Base Color
- Emissive Color
- Normal
- World Position Offset

Supports: Reflection, Glare<br>
Raypath: Continues by Reflection<br>

## Foliage
How to Get:<br>
- Shading Model: Two Sided Foliage
- Blend Mode: Masked

### Usable Material Pins:
- Base Color
- Emissive Color
- Opacity Mask
- Normal
- World Position Offset

Supports: Masked Opacity, Foliage-Specific Lighting<br>
Remarks: You must disable Tangent Space Normal and Force a World-Space Normal (like 0,0,1 for grass) in The Material Graph to get Correct Lighting<br>
Raypath: Terminates when Hitting this Material<br>

## Translucent
How to Get:<br>
- Shading Model: Default Lit
- Blend Mode: Translucent
- Refraction Method: Index of Refraction

### Usable Material Pins:
- Base Color
- Emissive Color
- Normal
- World Position Offset
- IOR

Supports: Translucency, Absorption by Distance, Simplified Reflection, Glare<br>
Remarks: Refraction is not Physicaly accurate as this Version of the renderer cant handle Total Internal Reflection<br>
Raypath: Continues by Refraction when Hitting this Material<br>

## Thin Translucent
How to Get:<br>
- Shading Model: Thin Translucent
- Blend Mode: Translucent
- Lighting Mode: Surface ForwardShading

### Usable Material Pins:
- Base Color
- Emissive Color
- Normal (Reflections Only)
- World Position Offset

Supports: Translucency, Tint, Simplified Reflection, Glare<br>
Remarks: Normal Maps in Refraction are not supported as the Refraction Pipeline is not Complete<br>
Raypath: Continues by Incident Vector<br>

## Water
How to Get:<br>
- Shading Model: Subsurface (I cant use SingleLayerWater as it messes with the Material Pins)
- Blend Mode: Translucent
- Refraction Method: Index of Refraction

### Usable Material Pins:
- Base Color
- Emissive Color
- Normal
- World Position Offset
- IOR

Supports: Translucency, Absorption by Distance, Simplified Refraction, Glare<br>
Remarks: Refraction is not Physicaly accurate as this Version of the renderer cant handle Total Internal Reflection<br>
Raypath: Continues by Reflection<br>

## Lit Transparent
How to Get:<br>
- Shading Model: Default Lit
- Blend Mode: Additive (Translucent is already taken by a different Shading Model
- Lighting Mode: Surface TranslucencyVolume (at least)

### Usable Material Pins:
- Base Color
- Emissive Color
- Opacity
- World Position Offset

Supports: Direct Lighting, Ambient Occlusion, Transparency<br>
Remarks: Intended for special Effects, not too Optimized<br>
Raypath: Continues by Incident Vector<br>

## Unlit
How to Get:<br>
- Shading Model: Unlit

### Usable Material Pins:
- Emissive Color
- Opacity (to use, set Blend Mode to Translucent)
- World Position Offset

Supports: Unlit Lighting, Optional Transparency<br>
Raypath: On Opaque: Terminates when Hitting this Material. On Transparent: Continues by Incident Vector<br>