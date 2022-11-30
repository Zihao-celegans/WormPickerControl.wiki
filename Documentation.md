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
#### success = WormPicker.AutoFocus()
Perform autofocusing on a plate (assuming the gantry is right above the spot the user want to focus onto)
| Parameters | Type | Description |
| ----------- | ----------- | ----------- |
| N.A.      | N.A. |N.A.|
| success | bool |True: successful execution <br /> False: error occured or execution failed|
### CalibOx
## Mid-level scripts

## High-level scripts