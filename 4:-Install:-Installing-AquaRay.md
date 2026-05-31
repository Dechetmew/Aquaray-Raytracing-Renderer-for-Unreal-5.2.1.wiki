*This page will be finished when v13 gets Released*

# Installing ~~Legacy~~ Versions v12 and Lower
Note: These versions may have a lot of bugs or might not even work

### DeferredShadingRenderer.h
- Overwrite RenderRayTracingPrimaryRaysView() Function Declaration at line 1083 with [this](https://github.com/Dechetmew/Aquaray-Raytracing-Renderer-for-Unreal-5.2.1/blob/main/Engine/Source/Runtime/Renderer/Private/DeferredShadingRenderer.h)
### RayTracingDebug.cpp
- Overwrite the if (DebugVisualizationMode == RAY_TRACING_DEBUG_VIZ_PRIMARY_RAYS) block at line 1680 with [this](https://github.com/Dechetmew/Aquaray-Raytracing-Renderer-for-Unreal-5.2.1/blob/main/Engine/Source/Runtime/Renderer/Private/RayTracing/RayTracingDebug.cpp)
### RayTracingPrimaryRays.cpp
- Overwrite the Whole file with [this](https://github.com/Dechetmew/Aquaray-Raytracing-Renderer-for-Unreal-5.2.1/blob/main/Engine/Source/Runtime/Renderer/Private/RayTracing/RayTracingPrimaryRays.cpp)
### Shaders
- Add all shaders from [here](https://github.com/Dechetmew/Aquaray-Raytracing-Renderer-for-Unreal-5.2.1/tree/main/Engine/Shaders/Private/Raytracing) into Engine/Shaders/Private/RayTracing