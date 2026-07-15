**WIKI is in development, some topics might not be finished or missing**

## Issue: "Visor + Vivecraft used together"

It can cause different problems, most common is broken height, you can be 4 meters while hands are normal.

Solution: Use only Visor or Vivecraft, not both

----

## Issue: "VR runtime not detected"

**Symptoms**

In latest.log  you see an error:
ERROR_FORM_FACTOR_UNAVAILABLE - it means no VR runtime detected

**What are the causes and solutions:**

If you use SteamVR runtime directly or through Steam Link/ Pico connect etc -  Enable OpenXR support

[How to enable OpenXR support](https://steamcommunity.com/sharedfiles/filedetails/?id=3343194613)

In other cases - VR runtime just not recognized / not found

----

## Issue: "The game is displayed on your desktop, but not in the headset"

This usually happens on systems with dual GPUs such as gaming laptops.

If your PC only has an Intel integrated GPU, then you won't be able to play Visor (VR + OpenGL don't like intel)

### Solution For Windows users:

You need to force your PC to use gaming GPU for java application

First, determine which Java executable is being used, the path may depend on launcher and mc version you are playing.

- Launch Visor you want to want to play on
- Open the windows Task Manager by right clicking the start button, or with CTRL+ALT+DELETE
- On the Processes Tab, right-click on “OpenJDK Platform binary” (or “Java(TM) Platform SE binary” for older versions) and choose ‘Open File Location’
- The location of the running java executable will open. Copy or save the path to this folder.

Secondly, set Windows to use the correct GPU

- Open the Settings App
- Go to Graphics Settings
- Select Desktop App and then Browse
- Browse to the folder, or paste the path in the navigation bar
- Select javaw.exe and click Add
- Expand the newly-added entry in the list and click Options
- Select ‘High Performance’ and click save

You might need to repeat this process for different mc versions, launchers

If problem is not resolved:
- Ensure you Headset is connected with PC (or plugged into dedicated GPU)
- If you are playing through SteamVR, make sure you configured it properly. (OpenXR supported)
- Ensure you actually have a dedicated GPU (not only Intel)

### Solution For Linux users:

If you know the solution for Linux, let us know, we will add it here

----