# Installation
Download and install **Visual Studio 2017** Community Edition (Free)\
https://visualstudio.microsoft.com/vs/express/

[Optional] [Vulkan SDK](https://www.lunarg.com/vulkan-sdk/) (required for a Vulkan sample)

# Repository
* Create a [Fork](https://help.github.com/articles/fork-a-repo/)
* Clone a local copy (current dev branch - "v2.0")\
` git clone -b v2.0 https://github.com/<your_user_name>/brofiler.git `
* Submit changes to your local fork
* Create a new [Pull Request](https://help.github.com/articles/creating-a-pull-request/) from your local branch to the master v2.0 branch to start a review process



# Generate Projects (Windows)
Run **GenerateProjects.bat** file in the root of the repository to generate project files.\
\
Alternatively you could generated a solution with selected set of features:\
**Basic**: Tools\Windows\premake5.exe vs2017\
**Basic+Fibers**: Tools\Windows\premake5.exe --Fibers vs2017\
**Basic+GPU**: Tools\Windows\premake5.exe --DX12 --Vulkan vs2017\
**All**: Tools\Windows\premake5.exe --DX12 --Vulkan --Fibers vs2017

# Open Runtime Solution in Visual Studio
Brofiler uses ETW for kernel tracing which requires administrator privileges for the runtime application that you are profiling.\
If you run your application from Visual Studio - your application inherits privileges from the Visual Studio.\
So we'll need to run Visual Studio 2017 as Administrator:\
[[https://github.com/bombomby/brofiler/blob/gh-pages/images/RunAsAdmin.png]]\
Then open solution from Visual Studio (Ctrl+O):\
**Build\vs2017\Brofiler.sln**

Select **ConsoleApp** as a startup project and run the app.\
There are a couple of other samples in the same solution that you could check:
* **ConsoleApp** (OS: Windows, Linux, MacOS)
* **WindowsD3D12** (OS: Windows, GAPI: DirectX12)
* **WindowsVulkan** (OS: Windows, GAPI: Vulkan)

# Open BrofilerApp(GUI) Solution in Visual Studio
BrofilerApp doesn't require administrator privileges.\
Solution file is here:\
**BrofilerApp\BrofilerApp_vs2017.sln**

# Taking a capture
Once you have a running sample - press "Start Profiling Session" button in BrofilerApp.\
[[https://github.com/bombomby/brofiler/blob/gh-pages/images/StartCapture.png]]\
Wait for a couple of seconds and press "Stop Profiling Session" to stop the capture and transfer all the data to the GUI.\
Once you have a capture - press "Save Capture" button to save it to your hard drive.

# BrofilerApp command line args
You could significantly speed up the development process by passing path to a capture as command line args:\
[[https://github.com/bombomby/brofiler/blob/gh-pages/images/CommandLineArgs.png]]\
Brofiler will automatically open specified capture on load.

# WPF Reference
Brofiler uses MahApps library - feel free to use any controls from there.\
Documentation is here: https://mahapps.com

Brofiler also has an integrated pack of vector icons based on ModernUIIcons.\
You could search for all the available icons here: http://modernuiicons.com