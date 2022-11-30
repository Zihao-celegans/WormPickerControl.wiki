# *Caenorhabditis elegans*
[*C. elegans*](https://en.wikipedia.org/wiki/Caenorhabditis_elegans) is a transparent nematode about 1mm in length, living in temperate soil environments. You can probably find the tiny worms in the yard in front of your house, but you will need a dissecting microscope to see them!

The worm is a window through which scientists can see how the living system functions. *C. elegans* is one of the most widely used genetic models in the life sciences due to its easy maintenance, optical transparency, and rapid life cycle. Studies in *C. elegans* have pioneered major fundamental advances in biology, including [programmed cell death](https://doi.org/10.1016/0012-1606(77)90158-0), [aging](https://doi.org/10.1038/366461a0), [RNA interference](https://doi.org/10.1038/35888), and [axon guidance](https://doi.org/10.1534/genetics.115.186262). Work with worms has pioneered important techniques in modern biology including [genome sequencing](https://www.science.org/doi/10.1126/science.282.5396.2012), [cell lineage tracing](https://doi.org/10.1016/0012-1606(77)90158-0), [gene editing](https://www.science.org/doi/10.1126/science.1207773), [electron microscopic reconstruction of neural connectivity](https://doi.org/10.1038/s41586-019-1352-7),demonstration of [green fluorescent protein](https://www.science.org/doi/10.1126/science.8303295), and [optogenetic manipulation of neural activity](https://doi.org/10.1098/rstb.2014.0212). Three Nobel Prizes have been given to the worm!

# WormPicker
Genetic manipulations in *C. elegans* have been performed by manual procedures in the past decades, involving identification of animals under a microscope and transfer of worms or embryos from one plate to another using a wire pick. While reliable and technically simple, manual methods are labor intensive, presenting challenges to large-scale experiments. Manual approaches rely on investigator-learned skills imposes a barrier to entry for scientists without *C. elegans* experience wishing to use this system.

To address the limitations of manual methods, we present [WormPicker](https://doi.org/10.1101/2022.11.18.517134), a robotic system capable of performing complex genetic manipulations and other tasks by imaging, phenotyping, and selectively transferring *C. elegans* on standard agar media, using comparable technique to current manual methods. Our system uses a motorized stage to move an imaging system and a robotic arm over an array of plates. Machine vision algorithms identify worms and assay their phenotypes, and the robotic arm transfers worms between plates using an electrically self-sterilized wire loop.

# WormPickerControl
In order for WormPicker to be useful for practical laboratory work, the basic elements of identifying and transferring worms need to be combined to form complex genetics procedures. To that end, we developed WormPickerControl, system control software for WormPicker.

WormPickerControl is written in Python for the frontend and C++ for the backend. The frontend is an Application Programming Interface (API), enabling the user to write scripts for specifying tasks to be performed by WormPicker. The API initiates resources, generates scripts, manages a set of scripts, and sends the script commands to the C++ backend. The C++ backend is responsible for coordinating the system to execute specific tasks, e.g. image acquisition, image processing, hardware control etc.

WormPickerControl is hosted on Github, the repository can be viewed and cloned at https://github.com/Zihao-celegans/WormPickerControl. See [Quick Start](https://github.com/Zihao-celegans/WormPickerControl/wiki/Quick-Start) to run WormPickerControl on your computer.

Improvements and updates will be released on a regular basis, please contact cfangyen@gmail.com if you have any questions or if you would like to contribute.

# WormPickerLib
We developed a library of source scripts, WormPickerLib, in the C++ backend of [WormPickerControl](https://github.com/Zihao-celegans/WormPickerControl/wiki#wormpickercontrol), executing each of which enables WormPicker to perform a specific task ranging from simple to complex. The user has access to WormPickerLib through the WormPickerControl API. The user has the flexibility to combine a set of scripts from WormPickerLib for generating custom protocols.

WormPickerLib contains scripts categorized into [low-](https://github.com/Zihao-celegans/WormPickerControl/wiki/Documentation#low-level-scripts), [mid-](https://github.com/Zihao-celegans/WormPickerControl/wiki/Documentation#mid-level-scripts), and [high-level](https://github.com/Zihao-celegans/WormPickerControl/wiki/Documentation#high-level-scripts) scripts.

The low-level scripts enable the system to execute individual basic actions, such as sterilizing the pick, finding a worm with some desired phenotypes, picking, and putting down the worm. The mid-level scripts are composed of multiple low-level scripts chained in series, for example, picking multiple animals with some desired phenotypes from a source to a destination. The high-level scripts are one iteration above the mid-level scripts, enabling the system to carry out complete *C. elegans* genetic procedures. The high-level scripts consist of a group of mid-level scripts arranged in a timed and conditional manner.

Details of WormPickerLib can be found in [Documentation](https://github.com/Zihao-celegans/WormPickerControl/wiki/Documentation#wormpickerlib).

Example scripts for common *C. elegans* procedures described in the [literature](https://doi.org/10.1101/2022.11.18.517134) can be found in [Examples](https://github.com/Zihao-celegans/WormPickerControl/wiki/Examples).

# Acknowledgements
In 2018, Christopher Fang-Yen (C.F.-Y.) and Anthony D. Fouad (A.D.F.) brought up the idea of building a robot to help people in *C. elegans* lab to pick worms, and built the first-generation WormPicker prototype. 

Zihao Li (Z.L.) joined the Fang-Yen Lab in 2019 and started building the second-generation prototype together with A.D.F., Peter D. Bowlin (P.D.B.), and Yuying Fan (Y.F.), until the summer of 2021. 

Since then, Z.L. has been working with Y.F., Siming He (S.H.) and Meng-Chuan Chang (M.-C.C.) for applying WormPicker to perform genetic experiments, during which the system has been optimized and equipped with new features. 

From now on, we continue developing and improving...

Building a robot is never easy. We thanks our brilliant team for making it happen!
