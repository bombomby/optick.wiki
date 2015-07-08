## Step 1: Download
Download and unzip archive with precompiled libraries:
* Brofiler.exe (GUI for visualizing results)
* Brofiler.h (Header to include)
* ProfilerCore64.lib (Library to link)
* ProfilerCore64.dll (DLL with implementation)
* EasyHook64.dll ([EasyHook](http://easyhook.codeplex.com/))
* ProfilerTest64.exe (Small console application to test profiler)

## Step 2: Integration
* Add recently unpacked directory to **Project Properties -> C/C++ -> Additional Include Directories**
* Add **ProfilerCore.lib** to **Project Properties -> Linker -> Input -> Additional Dependencies**
* Find Main Loop of your Game and insert **BROFILER_FRAME** macros:
```c++
#include "Brofiler.h"

while(true)
{ BROFILER_FRAME("YourThreadName")
  ...
}
```
* Copy **ProfilerCore64.dll** and **EasyHook64.dll** to your working directory

## Step 3: First Launch
Launch your Game.  
Launch Brofiler.exe.  
Click Start Button ![](http://brofiler.com/tutorial/start.jpg).  
![](http://brofiler.com/tutorial/progress.png)  
When you are ready click Stop Button ![](http://brofiler.com/tutorial/stop.jpg).  
If your see a picture similar to this one - everything is OK, move to the next step.
![](http://brofiler.com/tutorial/first_run.png)  

## Step 4: Instrumentation Mode
Add some profiling counters to your code.
```c++
#include "Brofiler.h"

//Just add BROFILE macros at the beginning of a function
void Engine::UpdateInput()
{ BROFILE

}
```

Add some profiling categories to your code (colorized counters).
```c++
#include "Brofiler.h"

//There is a lot of predefined standard colors
void Engine::UpdateLogic()
{ BROFILER_CATEGORY( "UpdateLogic", Profiler::Color::Orchid )
  
}
```
[[http://brofiler.com/tutorial/counters.png]]

## Step 5: Sampling Mode
Check suspect functions in the table.  
[[http://brofiler.com/tutorial/sampling_checked.png]]  
From now these functions are marked for sampling.  
All the code inside the scope of these functions will be sampled during next run.  
Click Start Button to start new profiling run, press Stop Button to get results.  
Click [[http://brofiler.com/tutorial/clear_sampling.png]] to clear all sampling scopes.[[http://brofiler.com/tutorial/sampling.png]]

## Step 6: Hooking Mode
Open any Sampling Frame. Click a checkbox in the table with sampling results to inject profiler counter inside this function.  
[[http://brofiler.com/tutorial/hooking_checked.png]]  
Get another profining run.  
Click [[http://brofiler.com/tutorial/hooking_icon.png]] to remove all injected counters.  
[[http://brofiler.com/tutorial/hooking.png]]

## Step 7: Source View
Double click on any row in the table will open Source View window.
[[http://brofiler.com/tutorial/source2.png]]

## Step 8: Save and Load
Click [[http://brofiler.com/tutorial/save_icon.png]] to save *.prof file with active session.  
Drag and Drop any *.prof file on the timeline to load it.
