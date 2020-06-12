# Integration
### Setup
1. Generate the solutions by executing *"netImgui\Build\GenerateProject.bat"* (outputed to *"netImgui\\Build\\_projects"*).
1. Open the solution *"vs2019_netImgui_Server.sln"* and build the **netImgui server application** (outputed to *"netImgui\\Build\\_bin"*).
1. Copy the content of *"netImgui\Code\Client"* to your codebase and add the files to your build process.

**Note**: Codebase intended only for Windows should be able to link the netImgui compiled libraries directly, instead of including the source files to your project.

### Code modifications
1. Modify *"NetImgui_Api.h"* to make sure the path to **Dear ImGui** is valid :
> #include <imgui.h>

* *"netImgui\Build\_projects\vs2019_netImgui_Sample.sln"* offer a good example of how to integrate netImgui to to code
