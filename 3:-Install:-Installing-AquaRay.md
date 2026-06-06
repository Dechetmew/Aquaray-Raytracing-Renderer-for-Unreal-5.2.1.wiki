# Installing ~~Legacy~~ Versions v12.1 and Lower
Note: These versions may have a lot of bugs or might not even work

### DeferredShadingRenderer.h
- Overwrite RenderRayTracingPrimaryRaysView() Function Declaration at line 1083 with [this](https://github.com/Dechetmew/Aquaray-Raytracing-Renderer-for-Unreal-5.2.1/blob/main/Engine/Source/Runtime/Renderer/Private/DeferredShadingRenderer.h)
### RayTracingDebug.cpp
- Overwrite the if (DebugVisualizationMode == RAY_TRACING_DEBUG_VIZ_PRIMARY_RAYS) block at line 1680 with [this](https://github.com/Dechetmew/Aquaray-Raytracing-Renderer-for-Unreal-5.2.1/blob/main/Engine/Source/Runtime/Renderer/Private/RayTracing/RayTracingDebug.cpp)
### RayTracingPrimaryRays.cpp
- Overwrite the Whole file with [this](https://github.com/Dechetmew/Aquaray-Raytracing-Renderer-for-Unreal-5.2.1/blob/main/Engine/Source/Runtime/Renderer/Private/RayTracing/RayTracingPrimaryRays.cpp)
### Shaders
- Add all shaders from [here](https://github.com/Dechetmew/Aquaray-Raytracing-Renderer-for-Unreal-5.2.1/tree/main/Engine/Shaders/Private/Raytracing) into Engine/Shaders/Private/RayTracing
### (Legacy) Launching the Project
- I recommend using the Sample Project to get Familiar with The Renderer<br>
- If Unreal Engine complains about Project Version, Select "Convert in place"<br>
- When Loaded, load the emptytestmap level<br>
- After that select the AquarayController Actor and in the Properties Panel click the "Enable AquaRay" Button to start the Renderer (and hope it doesnt blow up)<br>