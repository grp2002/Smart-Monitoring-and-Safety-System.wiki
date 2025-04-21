# For Developers and anyone who wants to clone this project:

- The `./src` folder contains the main source code for this project.

- Ignore the files inside `./src/TestingUtils/` folder. These files represent the work-in-progress version of code, which were kept as a backup while doing bug fixes and integrating new features during incremental development following **Test Driven Development (TDD)** methodology.

- Following files in the `./src` folder are not being used:
  1. `libcam2opencv.h`
  2. `libcam2opencv.cpp`

> The above files were added to capture the live Camera video using Raspberry Pi module 2 camera and displaying it using Qt for site surveillance.  
>  
> Our use case was to capture the camera video on motion detection and display it to the user using the `QImage` Qt widget. This code is using the **Libcam** library that utilizes the **signals and slots** event model, which is also used by **Qt** for event handling.  
>  
> Both Libcam and Qt use common keywords and concepts in their design, which worked fine in the global scope. However, using both Libcam and Qt together in same process space, where design requirements demand both, their engine conflicts with each other and generates segmentation issues and fatal errors. Because of this issue we have descoped the **Camera** version of our system for this work. But this is something we will explore in future to meet our system requirements. 
