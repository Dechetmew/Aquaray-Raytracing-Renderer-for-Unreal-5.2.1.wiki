*Note: In the future, I will set up a Proper Unreal Engine Fork. As of now Installation of the Renderer is Manual.*

# Installing AquaRay

### DeferredShadingRenderer.h
- Add two new Function Declarations from [Here](https://github.com/Dechetmew/Aquaray-Raytracing-Renderer-for-Unreal-5.2.1/blob/main/Engine/Source/Runtime/Renderer/Private/DeferredShadingRenderer.h)

### DeferredShadingRenderer.cpp
- Modify If-Else block adding AquaRayPrepareRayTracing() call
- Modify If-Else block inside if (IsRayTracingEnabled()) block
- Replace AnyRayTracingPassEnabled() Function
- Replace HasRayTracedOverlay() Function<br/>
All From [here](https://github.com/Dechetmew/Aquaray-Raytracing-Renderer-for-Unreal-5.2.1/blob/main/Engine/Source/Runtime/Renderer/Private/DeferredShadingRenderer.cpp)

### AquaRay.cpp
- Create a new folder called "AquaRay" inside `Engine\Source\Runtime\Renderer\Private\RayTracing`
- Add a new .cpp file from [here](https://github.com/Dechetmew/Aquaray-Raytracing-Renderer-for-Unreal-5.2.1/blob/main/Engine/Source/Runtime/Renderer/Private/RayTracing/AquaRay/AquaRay.cpp) into `Engine\Source\Runtime\Renderer\Private\RayTracing\AquaRay`
- The full path should look like this: `Engine\Source\Runtime\Renderer\Private\RayTracing\AquaRay\AquaRay.cpp`

### Shaders
- Create a new folder inside Engine\Shaders\Private\RayTracing
- Place all shaders from [here](https://github.com/Dechetmew/Aquaray-Raytracing-Renderer-for-Unreal-5.2.1/tree/main/Engine/Shaders/Private/RayTracing/AquaRay). The full path should look like this: `Engine\Shaders\Private\RayTracing\AquaRay\AquaRay.usf (and the rest)`