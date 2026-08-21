**WIKI is in development, some topics might not be finished or missing**
## Contents
1. [Does Visor support multiplayer?](#does-visor-support-multiplayer)
2. [Can I play with Intel GPU?](#can-i-play-with-intel-gpu)


## Does Visor support multiplayer?

### 1. Servers supporting Visor
(With Visor mod or plugin on server)

Yes, VR players and Non-VR players with Visor mod installed should see 
VR players movements as well as use all Visor features allowed by server

### 2. Servers not supporting Visor
(Without Visor mod or plugin on server)

Yes, you can join and play but with some limitations:
- Visor features requiring server-side support will not work
- Some anticheats may block your movements and world interactions, because VR behaves non-PC way
- All other players will see u as usual PC player

### 3. Visor and vanilla servers support
Yes, with VisorPlugin from 0.5.0

----

## Can I play with Intel GPU?

Yes you can!
From 0.5.0beta we added support for GPUs and VR runtimes not supporting OpenGL

Visor can use Vulkan as a bridge between Minecraft rendering and VR.

The idea is the following:
1. There is Minecraft and VR rendering separately
2. Visor render minecraft frames for eyes and send them through Vulkan API, not OpenGL

So, that way, minecraft stays openGL, but interaction with VR is through Vulkan.
It does not need Vulkan mod or 26.2 to work

By default, Visor should detect you are using intel and auto switch to Vulkan.
But it does not always work.

To manually enable Vulkan:
- Go to VRSettings -> Rendering
- Find GraphicsAPI option and set it to Vulkan
- Restart game or VR session (with button in main menu)


----