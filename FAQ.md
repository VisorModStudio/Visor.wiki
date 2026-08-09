**WIKI is in development, some topics might not be finished or missing**
## Contents
1. [Does Visor support multiplayer?](#does-visor-support-multiplayer)
2. [Can I play with Intel GPU?](#can-i-play-with-intel-gpu)


## Does Visor support multiplayer?

1. You can join servers not supporting Visor and play with some limitations

(no twoHanded gameplay, no teleportation movement and anything what requires server-side supporting Visor) 

The other thing, is that some anticheats may block your movements and world interactions, because VR behaves non-PC way

All other players will see u as usual PC player

2. Full server support of Visor

Just add Visor mod to your server.
VR players and Non-VR players using Visor should see VR players body as well as being able to use all the Visor server side features (twoHanded, teleportation etc)


3. Visor and vanilla servers support

With VisorPlugin from 0.5.0

----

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