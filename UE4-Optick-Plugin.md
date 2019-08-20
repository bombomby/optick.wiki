Optick provides a seamless integration with Unreal Engine. Specifically designed plugin hooks into UE4 integrated profiling system and automatically collects all the events wrapped with `QUICK_SCOPE_CYCLE_COUNTER` macro. This plugin also includes all tools and features coming with Optick: 
- Thread Timeline View
- Sampling
- Switch-contexts
- CPU Cores
- Syscalls
- Screenshots

You could download the latest version of the plugin from the [here](https://github.com/bombomby/optick/releases).

1) Copy the contents of the downloaded zip archive into UE4 plugins folder:<br/>
   C:\Program Files\Epic Games\UE_4.22\Engine\Plugins\Performance\
2) Launch UE4Editor.exe
> :warning: Optick uses ETW to collect kernel-level event (Sampling, Switch-contexts, CPU cores) which requires Admin Privileges to run.<br/>
If you need any of these kernel events - you'll need to run UE4Editor.exe(or VisualStudio) as administrator.<br/>
[[https://github.com/bombomby/brofiler/blob/gh-pages/images/RunAsAdmin.png]]
3) Enable OptickPlugin: Edit => Plugins => Performance => Optick
[[https://github.com/bombomby/brofiler/blob/gh-pages/images/UE4_Optick_0.png]]
4) Click on the Optick button to open Optick GUI
[[https://github.com/bombomby/brofiler/blob/gh-pages/images/UE4_Optick_1.png]]
5) Press "Start Capture"/"Stop Capture" to start/stop profiling session
[[https://github.com/bombomby/brofiler/blob/gh-pages/images/UE4_Optick_2.png]]
