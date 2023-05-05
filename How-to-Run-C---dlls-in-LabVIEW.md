LabView runs C++ code via imported DLLs.
 
In Visual Studio:
1.	Create a new project in Visual Studio using the dll template.
2.	Change the settings at the top ribbon (near "Local Windows Debugger") to "Debug" and "x64". (LabView only runs x64 dlls.)
3.	Project>Add New File>Header file (.h), name it the name of the project.
4.	Declare functions you want to be exported to LabView (e.g. double square(double num);).
5.	In front of declaration add extern "C" __declspec(dllexport) (e.g. extern "C" __declspec(dllexport) double square(double num); )
6.	Create .cpp file in the project section (right click on project>add new item>.cpp file), name it the name of the project.
7.	Define the C++ functions in this .cpp file (e.g. double square(double num){return num_*num;}). 
8.	In front of functions that are going to be used in LabView,  add __declspec(dllexport) (e.g. __declspec(dllexport) double square(double num){return num*num;} )
9.	Once finished, build the solution via Build>build solution
 
In LabView:
1.	Tools>import>Shared Library (.dll)
2.	Create or update
3.	Choose the locations. Default Locations are %USER%/source/repos/%PROJECTNAME%/x64/Debug/%PROJECTNAME%.dll for the dll and %USER%/source/repos/%PROJECTNAME%/%PROJECTNAME%/%PROJECTNAME%.h for the header file.
4.	Include libraries if needed
5.	Choose default path for VI.
6.	Choose which functions you want to include, make sure their input/output data types are consistent with what you want (e.g. double for decimal number, string for text, etc).
7.	Finish Setup
8.	Now you can add your functions to the block diagram in LabView. Right Click > click the 'more' arrows at the bottom> user libraries>….

