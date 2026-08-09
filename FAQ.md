**WIKI is in development, some topics might not be finished or missing**

## Can I play with Intel GPU?

Yes you can!
From 0.5.0beta we added support for GPUs and VR runtimes that does not support OpenGL

Visor can use Vulkan as a bridge between Minecraft rendering and VR.

By default, Visor should detect you are using intel and auto switch to Vulkan.
But it does not always work.

To manually enable Vulkan:
- Go to VRSettings -> Rendering
- Find GraphicsAPI option and set it to Vulkan


----