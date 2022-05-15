Optick provides seamless integration with Unreal Engine. Specifically designed plugin hooks into UE5 integrated profiling system and automatically collects all the events wrapped with `QUICK_SCOPE_CYCLE_COUNTER` macro. This plugin also includes all tools and features coming with Optick: 
- Thread Timeline View
- Sampling
- Switch-contexts
- CPU Cores
- GPU Counters
- Syscalls
- Screenshots

You could install the latest version of the plugin here through UE5 Marketplace:
https://www.unrealengine.com/marketplace/en-US/product/optick-super-lightweight-performance-profiler

1) Launch UnrealEditor.exe
> :warning: Optick uses ETW to collect kernel-level events (Sampling, Switch-contexts, CPU cores) which require Admin Privileges to run. If you need kernel events - you'll need to run UnrealEngine.exe(or VisualStudio) as administrator.<br/>
[[https://github.com/bombomby/brofiler/blob/gh-pages/images/UE5_RunAsAdmin.jpg]]
[[https://github.com/bombomby/brofiler/blob/gh-pages/images/RunAsAdmin.png]]
2) Enable OptickPlugin: Edit => Plugins => Performance => Optick
[[https://github.com/bombomby/brofiler/blob/gh-pages/images/UE5_Plugins.jpg]]
3) Open Optick GUI: Tools => Open Optick Profiler
[[https://github.com/bombomby/brofiler/blob/gh-pages/images/UE5_OpenOptick.jpg]]
4) Press "Start/Stop Profiling Session" button to start and stop the profiling session
[[https://github.com/bombomby/brofiler/blob/gh-pages/images/UE5_OptickGUI.jpg]]

### Video Tutorials
1) Basic GUI Navigation<br/>
 [![Watch video tutorial on Youtube](https://github.com/bombomby/brofiler/blob/gh-pages/images/VideoThumbnail.jpg)](https://www.youtube.com/watch?v=p57TV5342fo)