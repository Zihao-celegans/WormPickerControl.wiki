# Repository Description
## [WormPicker](https://github.com/Zihao-celegans/WormPickerControl/tree/main/WormPicker)
Contains C++ source code for controlling WormPicker hardware for task implementation

## [WormPickerPythonWrapper](https://github.com/Zihao-celegans/WormPickerControl/tree/main/WormPickerPythonWrapper)
Contains Python source code for running the WormPickerControl API, through which C++ source code in WormPicker can be called

## [ActivityAnalyzer](https://github.com/Zihao-celegans/WormPickerControl/tree/main/ActivityAnalyzer)
Contains Python source code for image analysis, majority of which adopts machine learning


# WormPickerLib
## Low-level scripts

### AutoFocus
'''python
**success = WormPicker.AutoFocus()**
'''
Perform autofocusing on a plate (assuming the gantry is right above the spot the user want to focus onto)
| Parameters | Type | Description |
| ----------- | ----------- | ----------- |
| success | bool |True: successful execution <br /> False: error occured or execution failed|

### CalibOx
'''python
**success = WormPicker.CalibOx(movement = 2, show_img = False)**
'''
Measure how many pixel-shift in the low-mag image corresponding to one unit movement in OxCNC. The pixel-shift is assayed by template matching operation performed on images before and after OxCNC movement. Note: This script action assumes there has been a clear definite pattern, e.g. a micrometer calibration slide with clean white background, in the center of camera FOV already.




## Mid-level scripts

## High-level scripts