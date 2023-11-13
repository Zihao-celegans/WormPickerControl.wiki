
# WormPickerControl
WormPickerControl is control system software for [WormPicker](https://academic.oup.com/pnasnexus/article/2/7/pgad197/7218344). WormPickerControl is written in Python for the frontend and C++ for the backend. The frontend is an Application Programming Interface (API), enabling the user to write scripts for specifying tasks to be performed by WormPicker. The API initiates resources, generates scripts, manages a set of scripts, and sends the script commands to the C++ backend. The C++ backend is responsible for coordinating the system to execute specific tasks, e.g. image acquisition, image processing, hardware control etc.

WormPickerControl is hosted on Github, the repository can be viewed and cloned at https://github.com/Zihao-celegans/WormPickerControl. See [Quick Start](https://github.com/Zihao-celegans/WormPickerControl/wiki/Quick-Start) to run WormPickerControl on your computer.

# WormPickerLib
We developed a library of source scripts, WormPickerLib, in the C++ backend of [WormPickerControl](https://github.com/Zihao-celegans/WormPickerControl/wiki#wormpickercontrol), executing each of which enables WormPicker to perform a specific task ranging from simple to complex. The user has access to WormPickerLib through the WormPickerControl API. The user has the flexibility to combine a set of scripts from WormPickerLib for generating custom protocols.

WormPickerLib contains scripts categorized into [low-](https://github.com/Zihao-celegans/WormPickerControl/wiki/Documentation#low-level-scripts), [mid-](https://github.com/Zihao-celegans/WormPickerControl/wiki/Documentation#mid-level-scripts), and [high-level](https://github.com/Zihao-celegans/WormPickerControl/wiki/Documentation#high-level-scripts) scripts.

The low-level scripts enable the system to execute individual basic actions, such as sterilizing the pick, finding a worm with some desired phenotypes, picking, and putting down the worm. The mid-level scripts are composed of multiple low-level scripts chained in series, for example, picking multiple animals with some desired phenotypes from a source to a destination. The high-level scripts are one iteration above the mid-level scripts, enabling the system to carry out complete *C. elegans* genetic procedures. The high-level scripts consist of a group of mid-level scripts arranged in a timed and conditional manner.

Details of WormPickerLib can be found in [Documentation](https://github.com/Zihao-celegans/WormPickerControl/wiki/Documentation#wormpickerlib).

Example scripts for common *C. elegans* procedures described in the [literature](https://academic.oup.com/pnasnexus/article/2/7/pgad197/7218344) can be found in [Examples](https://github.com/Zihao-celegans/WormPickerControl/wiki/Examples).
