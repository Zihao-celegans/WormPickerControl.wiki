
# WormPickerControl
WormPickerControl is written in Python for the frontend and C++ for the backend. The frontend is an Application Programming Interface (API), enabling the user to write scripts for specifying tasks to be performed by WormPicker. The API initiates resources, generates scripts, manages a set of scripts, and sends the script commands to the C++ backend. The C++ backend is responsible for coordinating the system to execute specific tasks, e.g. image acquisition, image processing, hardware control etc.

WormPickerControl is hosted on Github, the repository can be viewed and cloned at https://github.com/Zihao-celegans/WormPickerControl. See [Quick Start](https://github.com/Zihao-celegans/WormPickerControl/wiki/Quick-Start) to run WormPickerControl on your computer.

# WormPickerLib
We developed a library of source scripts, WormPickerLib, in the C++ backend of [WormPickerControl](https://github.com/Zihao-celegans/WormPickerControl/wiki#wormpickercontrol), executing each of which enables WormPicker to perform a specific task ranging from simple to complex. The user has access to WormPickerLib through the WormPickerControl API. The user has the flexibility to combine a set of scripts from WormPickerLib for generating custom protocols.

WormPickerLib contains scripts categorized into [low-](https://github.com/Zihao-celegans/WormPickerControl/wiki/Documentation#low-level-scripts), [mid-](https://github.com/Zihao-celegans/WormPickerControl/wiki/Documentation#mid-level-scripts), and [high-level](https://github.com/Zihao-celegans/WormPickerControl/wiki/Documentation#high-level-scripts) scripts.

The low-level scripts enable the system to execute individual basic actions, such as sterilizing the pick, finding a worm with some desired phenotypes, picking, and putting down the worm. The mid-level scripts are composed of multiple low-level scripts chained in series, for example, picking multiple animals with some desired phenotypes from a source to a destination. The high-level scripts are one iteration above the mid-level scripts, enabling the system to carry out complete *C. elegans* genetic procedures. The high-level scripts consist of a group of mid-level scripts arranged in a timed and conditional manner.

Details of WormPickerLib can be found in [Documentation](https://github.com/Zihao-celegans/WormPickerControl/wiki/Documentation#wormpickerlib).

Example scripts for common *C. elegans* procedures described in the [literature](https://doi.org/10.1101/2022.11.18.517134) can be found in [Examples](https://github.com/Zihao-celegans/WormPickerControl/wiki/Examples).

# Acknowledgements
In 2018, Christopher Fang-Yen (C.F.-Y.) and Anthony D. Fouad (A.D.F.) brought up the idea of building a robot to help people in *C. elegans* lab to pick worms, and built the first-generation WormPicker prototype. Zihao Li (Z.L.) joined the Fang-Yen Lab in 2019 and started building the second-generation prototype together with A.D.F., Peter D. Bowlin (P.D.B.), and Yuying Fan (Y.F.), until the summer of 2021. Since then, Z.L. has been working with Y.F., Siming He (S.H.) and Meng-Chuan Chang (M.-C.C.) for applying WormPicker to perform genetic experiments, during which the system has been optimized and equipped with new features. 

From now on, we continue developing and improving...

Building a robot is never easy. We thanks our brilliant team for making this happen!
