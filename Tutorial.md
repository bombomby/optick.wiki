## Step 1: Download
Download and unzip archive with precompiled libraries:
* Brofiler.exe (GUI for visualizing results)
* Profiler.h (Header to include)
* ProfilerCore.lib (Library to link)
* ProfilerCore.dll (DLL with implementation)
* EasyHook32.dll ([EasyHook](http://easyhook.codeplex.com/))
* ProfilerTest.exe (Small console application to test profiler)

## Step 2: Integration
* Add recently unpacked directory to **Project Properties -> C/C++ -> Additional Include Directories**
* Add **ProfilerCore.lib** to **Project Properties -> Linker -> Input -> Additional Dependencies**
* Find your Main Loop and insert include and PROFILER_FRAME macros:
```c++
#include "Profiler.h"

while(true)
{ PROFILER_FRAME
  ...
}
```

## Step 3: Test
Launch Brofiler.exe
Click Start Button ![](http://brofiler.com/tutorial/start.jpg), then after a while click Stop Button ![](http://brofiler.com/tutorial/stop.jpg).
