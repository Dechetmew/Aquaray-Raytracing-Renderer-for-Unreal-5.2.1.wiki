# How to Use the Controller actor

- Currently the Raytracer is controlled using a Blueprint actor that must be placed in the scene
- You can find the Actor inside the Example Project
- It uses Material Parameter Collections to send values to the Shader (In the future, some of the settings will be upgraded to use proper CVars)
- NOTE: All settings have lower and Upper Bounds hardcoded in the Shader, Modify at your own Risk

## Buttons
**Apply Settings** - Sets all Changes and values to the Shader<br>
**Recompile Shaders** - Forces the Editor to Recompile all Shaders that were edited, Usefull for Shader Development<br>
**Enable Aquaray** - Replaces the Default Shading Pipeline with AquaRay<br>
**Disable Aquaray** - Switches back to Vannila Rendering<br>

# Settings
## POST - Modifies Settings Related to the Post Process Material
- Use Bloom - Enables Bloom
- Exposure - Adjusts Exposure
- Bloom Intensity - Adjusts Bloom

## WORLD - Modifies Settings Related to the Scene
- Sky Texture - Sets a HDRI Backdrop
- Sky Texture Rotation - Rotates the Sky Texture
- Disable Built-In Skylight - Disables the Skylight Actor Attached to the Controller
- Primary Light Color - Sets the Sun/Moon Light Color
- Primary Light Direction/Height - Sets the Sun/Moon Direction

## RT - Settings Related to the Shader Itself
- MAX STEPS - Maximum Amount of Main Rays per Pixel
- Sky Visual Brightness - Adjust HDRI Sky Brightness
- Enable Shadow Opacity - Makes Shadows from Transparent Surfaces Evaluate Opacity (Applies only to Select Shading Models)
- Enable Light Shadows on Foliage - Enables Shadows from Point Lights on Foliage
- Detail Lighting Mode - Currently the Raytracer uses a Silly 5 Ray Kernel Sampler for More Complex Lighting. Will be replaced with proper Lighting Soon hopefully. 0=DISABLED, 1=AMBIENT OCCLUSION, 2=AMBIENT OCCLUSION + GLOW FROM EMISSIVE SURFACES
- Debug Viewmode - Switches between Various Debug Visualisations. Refer to AquarayMain.usf (at the bottom of the file) for All Available Values