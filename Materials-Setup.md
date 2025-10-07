# How to Set Up Shading Models
- Materials In Aquaray Work Differently than in Vannila Unreal Engine<br>
- Currently only Shading Models present here Are Supported. More to come in the Future<br>
- You can see examples of these Materials in The Sample Project

## Default Lit Opaque
How to Get:<br>
- Shading Model: Default Lit
- Blende Mode: Opaque

### Usable Material Pins:
- Base Color
- Metallic
- Specular
- Roughness
- Emissive Color
- Normal
- World Position Offset

Supports: Direct Lighting, Detail Lighting<br>
Remarks: The Main Raypath Terminates when Hitting this Material<br>

## Unlit Opaque
How to Get:<br>
- Shading Model: Unlit
- Blende Mode: Opaque

### Usable Material Pins:
- Emissive Color
- World Position Offset

Supports: Nothing<br>
Remarks: The Main Raypath Terminates when Hitting this Material<br>

## Unlit Transparent
How to Get:<br>
- Shading Model: Unlit
- Blende Mode: Translucent

### Usable Material Pins:
- Emissive Color
- Opacity
- World Position Offset

Supports: Transparency<br>
Remarks: Surface Terminates Raypath when Opacity is above Treshold. Surface Continues Raypath when Opacity is Lower than Treshold<br>