# Getting Started

## Downloads
* Download Visual Studio Community 2022 (https://visualstudio.microsoft.com/vs/) to view and edit C/C++ code.
* Download LabVIEW from the UW software library (https://it.wisc.edu/services/software/).
* Download the Touch X device driver (https://s3.amazonaws.com/dl.3dsystems.com/binaries/Sensable/driver/Touch_Device_Driver_2023.1.4.exe) to calibrate and connect the device.
* Download the OpenHaptics toolkit, which provides a library of convenient functions for the haptic pen (https://support.3dsystems.com/s/article/OpenHaptics-for-Windows-Developer-Edition-v35?language=en_US).
* Download GitHub Desktop to easily manage changes you make to the code https://desktop.github.com/.
* Download the Nanonis programming interface LabVIEW library (can be copied from C:\Program Files\National Instruments\LabVIEW 2017\user.lib\ folder of the STM computer).


## Setup
* Clone the 'LabVIEW-VIs', 'Haptic-Programming-Interface',  repositories using GitHub desktop.
* Copy the Haptic Prog Interface library from the Haptic Programming interface repository to the user.lib folder of the LabVIEW version of your choice.
* Run 'Touch Smart Setup', and make sure there are no errors in calibrating the pen. See 'Common Issues' for a guide to fix any errors that may occur.

## Quick Start Guide
The following guide provides a brief overview in using the API in LabVIEW. Note that pressing `Ctrl+H` in the LabVIEW block diagram and hovering over a VI of interest will show the documentation for each VI included in the library. As such, this guide will only provide a brief introduction on how to get started, and will not explain every single VI's function in detail.

Note that, while this library was made with Nanonis's LabVIEW API in mind, it is compatible with any signal that can be called by LabVIEW. In order to optimize for speed, the SPM control software should be contained within its own while loop, and be run concurrently to the loop described below. Data between the two should be exchanged using local variables, outlined below.

### Initialization

First, we initialize the haptic workspace, as shown in the image below. First, the *Start.vi VI** starts the main haptic loop, initializing the haptic pen from the C++ back end. This VI must be run before any other. It takes 'write mode', 'read mode', and 'custom mode' as inputs, depending on how the user wants to run the haptic pen. This VI must be run only once, and placed outside of any while loops.

![image](https://github.com/HapticSPM/.github/assets/86249555/dd0f36cc-234c-4104-b885-15c29657c9bb)

Next, we run the **Surface Force Set.vi**, which is used to select what type of force will be experienced by the haptic pen from the surface. This vi can be placed inside or outside a while loop, depending on if the user desires to dynamically or statically change the type of force.

![image](https://github.com/HapticSPM/.github/assets/86249555/ac825eb2-e5e3-4f2a-9b87-487a0fc4a78a)

Next, we run **Position (Reframed) Get.vi**, which should be placed within the while loop. This vi inputs the frame parameters from the SPM software, and returns scaled values which can then be passed to the SPM software.

![image](https://github.com/HapticSPM/.github/assets/86249555/840fbec0-da67-4103-873d-e0276fbc2cb8)

Lastly, we run **Signal Input.vi**, which passes the signal to be converted to a force from the SPM software to the haptic pen, which is then converted to the force using the parameters from the **Surface Force Set.vi**. This VI also has a gain for further scaling.

![image](https://github.com/HapticSPM/.github/assets/86249555/97a90b41-2c5b-4a99-88ca-a99ace3a36db)

There are many more VIs that allow for configuration, but this is the simplest program to run an SPM using a haptic pen:

![image](https://github.com/HapticSPM/.github/assets/86249555/40f62fec-a839-4485-be26-aa8d832c85cc)


