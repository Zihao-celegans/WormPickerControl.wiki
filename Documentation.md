# [Releases](https://github.com/Zihao-celegans/WormPickerControl/releases)
The source code and other files necessary for [WormPickerControl](https://github.com/Zihao-celegans/WormPickerControl/wiki#wormpickercontrol) execution can be downloaded [here](https://github.com/Zihao-celegans/WormPickerControl/releases). 

## Source code
-[WormPicker](https://github.com/Zihao-celegans/WormPickerControl/tree/main/WormPicker)

C++ source code for controlling WormPicker hardware for task implementation

-[WormPickerPythonWrapper](https://github.com/Zihao-celegans/WormPickerControl/tree/main/WormPickerPythonWrapper)

Python source code for running the WormPickerControl API, through which C++ source code in [WormPicker](https://github.com/Zihao-celegans/WormPickerControl/tree/main/WormPicker) can be called

-[ActivityAnalyzer](https://github.com/Zihao-celegans/WormPickerControl/tree/main/ActivityAnalyzer)

Python source code for image analysis, the majority of which adopts machine learning

-[Gene_Map_Post_Proc_Script](https://github.com/Zihao-celegans/WormPickerControl/tree/main/Gene_Map_Post_Proc_Script)

MatLab data processing scripts for the genetic mapping experiment (Supplementary Fig. 13) presented in the [WormPicker paper](https://www.biorxiv.org/content/10.1101/2022.11.18.517134v1.abstract).

## .pth and .onnx
Network (PTH/ONNX) files for the machine-learning algorithms used by [WormPickerControl](https://github.com/Zihao-celegans/WormPickerControl/wiki#wormpickercontrol)

## WormPickerLib.exe
[WormPickerLib](https://github.com/Zihao-celegans/WormPickerControl/wiki#wormpickerlib) compiled as an executable (EXE) file

## config.json
Configuration (JSON) file for [WormPickerControl](https://github.com/Zihao-celegans/WormPickerControl/wiki#wormpickercontrol) execution




# WormPickerLib
## Low-level scripts

### AutoFocus
```python
success = WormPicker.AutoFocus()
```
Perform autofocusing on a plate (assuming the gantry is right above the spot the user wants to focus onto)
| Parameters | Type | Description |
| ----------- | ----------- | ----------- |
| success | bool |True: successful execution <br /> False: error occured or execution failed|


### CalibOx
```python
success = WormPicker.CalibOx(movement = 2, show_img = False)
```
Measure how many pixel-shift in the low-mag image correspond to one unit movement in OxCNC. The pixel-shift is assayed by template matching operation performed on images before and after OxCNC movement. Note: This script action assumes there has been a clear definite pattern, e.g. a micrometer calibration slide with clean white background, in the center of camera FOV already.
| Parameters | Type | Description |
| ----------- | ----------- | ----------- |
| movement  | float |  OxCNC movement (in mm) for measuring pixel-shift |
| show_img | bool | True: show intermediate result images while computing the pixel shift <br /> False: do not show any image|
| success | bool |True: successful execution <br /> False: error occurred or execution failed|

### CalibPick
```python
success = WormPicker.CalibPick(start_pos1, start_pos2, start_pos3, range = 30, step_sz = 2)
```
Calibrate the pick position in the FOV of the machine vision camera. Mapping the pick tip position with the coordinates of servo motors, while the pick is raster scanning in the FOV.
| Parameters | Type | Description |
| ----------- | ----------- | ----------- |
|start_pos1    |          int                    |   start position of servo 1, corresponding to the right upper corner
|start_pos2    |         int                     |   start position of servo 2, corresponding to the right upper corner
|start_pos3    |        int                      |   start position of servo 3, corresponding to the right upper corner 
|range         |          int                    |    range of servo movement for calibration
|step_sz       |          int                    |     step size of incremental movement for pick raster scanning
|success       |bool                             | True: successful execution <br /> False: error occurred or execution failed

### CenterWorm
```python
success = WormPicker.CenterWorm(idx_plate, pickable_only = True, set_pick_to_start = False)
```
Attempt to find and center a worm with the desired phenotype. Move to a random offset within the plate, find all worms, center the one closest to the high-mag FOV, and check if it's a matching phenotype. Repeat the process until we find a match (or give up after multiple tries).
| Parameters | Type | Description |
| ----------- | ----------- | ----------- |
|idx_plate              |PlateIndex object          | (row and col) of the plate on which the user will center the worm
|pickable_only          | bool                      | True: Only center to worms within the pickable region of the plate <br /> False: otherwise
|set_pick_to_start      | bool                      | True: Immediately position the pick to the start position once we've found a worm <br /> False: otherwise
|success                | bool                      | True: successful execution <br /> False: error occurred or execution failed

### HeatPick
```python
success = WormPicker.HeatPick(self, heat_time = 2, cool_time = 0.2)
```
Perform sterilization to pick by sending an electric current
| Parameters | Type | Description |
| ----------- | ----------- | ----------- |
|heat_time    |           int      | Heating time (second)
|cool_time    |           float    | Waiting time for cooling (second)
|Success      |            bool    |True: successful execution <br /> False: error occurred or execution failed

### MoveToPlate
```python
success = MoveToPlate(idx_plate, directly = True, steril = False, rand_offset = False, 
                      pick_out_FOV = False, manage_lid = False, focus = False)
```
Move the gantry/camera above a plate at a specified row and column
| Parameters | Type | Description |
| ----------- | ----------- | ----------- |
|idx_plate    |           PlateIndex object         |  (row and col) of the plate the user wants to move to
|directly     |           bool                      |  True: Go directly to plate <br />  False: Go to with raise; 
|steril       |           bool                      |  True: Sterilize during motion <br /> False: move without sterilizing the pick
|rand_offset  |           bool                      |  True: Add random offset <br /> False: Do not add a random offset
|pick_out_FOV |           bool                      |  True: Move the pick out of view of the camera (we typically only care about this if we're moving to the source plate) <br /> False: Do not move the pick out of view of the camera
|manage_lid   |           bool                      |  True: Manage lids when moving to the plate <br /> False: move to plate without managing lids
|focus        |           bool                      |  True: Perform laser autofocus after moving (Typically used here if moving to destination plate to drop a worm) <br /> False: Do not perform laser autofocus
|success      |            bool                     |   True: successful execution <br /> False: error occured or execution failed

### Phenotype
```python
success = WormPicker.Phenotype(sex_type = 0, gfp_type = 0, rfp_type = 0, morph_type = 0, 
                               desired_stage = 0, num_gfp_spots = 1, num_rfp_spots = 1)
```
Attempt to phenotype any worms in the high mag image and check them against the desired phenotype.
| Parameters | Type | Description |
| ----------- | ----------- | ----------- |
|sex_type     |           int             |            Type of sex wanted <br /> - 0: No sex phenotyping i.e. whatever sex is fine <br /> - 1: Hermaphrodite is wanted <br /> - 2: Male is wanted
|gfp_type     |           int             |            Type of GFP wanted <br /> - 0: No GFP phenotyping <br /> - 1: GFP worm is wanted <br /> - 2: non-GFP worm is wanted
|rfp_type     |           int             |           Type of RFP wanted <br /> - 0: No RFP phenotyping <br /> - 1: RFP worm is wanted <br /> - 2: non-RFP worm is wanted
|morph_type   |           int             |           Type of morphology wanted <br /> - 0: No morphology phenotyping <br /> - 1: "Normal" worm wanted <br /> - 2: Dumpy worm wanted
|desired_stage |          int             |           Developmental stage wanted <br /> - 0: No staging required <br /> - 1: Adult <br /> - 2: L4 <br /> - 3: L3 <br /> - 4: L2 <br /> - 5: L1
|num_gfp_spots |          int             |           Number of GFP spots expected on a single worm (only needed if searching for GFP worms)|
|num_rfp_spots |          int             |           Number of RFP spots expected on a single worm (only needed if searching for RFP worms)|
|success       |           bool           |             True: successful execution <br /> False: error occurred or execution failed


### SpeedPick
```python
success = WormPicker.SpeedPick(dig_amount = 5, sweep_amount = 15, pause_time = 0.0, 
                               restore_height_after = False, center_during_pick = True, picking_mode = 0)
```
Perform a single picking action on the agar surface.

| Parameters  | Type        | Description |
| ----------- | ----------- | ----------- |
|dig_amount   |           int             |            Dig amount, dxl units
|sweep_amount |           int             |            Sweep amount, dxl units
|pause_time   |           float           |            Pause time (seconds)
|restore_height_after    | bool           |            Restore height after - i.e. don't learn touch height from this picking operation
|center_during_pick      | bool           |            Do centering during the pick
|picking_mode            | int            |            The picking mode <br /> - 0: AUTO = automatically find worm before picking <br /> - 1: MANUAL = user clicks on worm before picking
|success                 | bool           |            True: successful execution <br /> False: error occurred or execution failed

### SpeedDrop
```python
success = WormPicker.SpeedDrop(dig_amount = 3, sweep_amount = -18, pause_time = 2.0, 
                               restore_height_after = False, center_during_pick = False, picking_mode = 0)
```
Perform a single dropping action on the agar surface.
| Parameters  | Type        | Description |
| ----------- | ----------- | ----------- |
|dig_amount   |           int             |            Dig amount, dxl units
|sweep_amount |           int             |            Sweep amount, dxl units
|pause_time   |           float           |            Pause time (seconds)
|restore_height_after   | bool            |            Restore height after - i.e. don't learn touch height from this picking operation
|center_during_pick     | bool            |            Do centering during the pick
|picking_mode           | int             |            The picking mode <br /> - 0: AUTO = automatically find a place to drop <br /> - 1: MANUAL = user clicks on a spot for dropping
|success                |  bool           |            True: successful execution <br /> False: error occurred or execution failed
                                        
## Mid-level scripts
### PickNWorms
```python
success = WormPicker.PickNWorms(idx_src, idx_dest, idx_inter, num_worm, Phenotype, strain, genNum)
```
Transfer multiple (N) worms matching specified phenotypes from one source plate to one destination plate.
| Parameters  | Type        | Description |
| ----------- | ----------- | ----------- |
|idx_src      |           PlateIndex object       |    (row and col) of source plate
|idx_dest     |           PlateIndex object       |    (row and col) of destination plate
|idx_inter    |           PlateIndex object       |    (row and col) of intermediate picking plate
|num_worm     |           int                     |    number of worms to transfer from source to destination
|Phenotype    |           Phenotype object        |    desired phenotype of worms to be transferred
|strain       |           string                  |    the strain of worms to be transferred
|genNum       |           int                     |    the generation number of worms in the destination plate
|success      |           bool                    |    True: successful execution <br /> False: error occured or execution failed

### ScreenOnePlate
```python
success = WormPicker.ScreenOnePlate(idx_plate, num_worm, want_spec_phenotype = False, 
                                    phenotype = Phenotype.Phenotype(), thresh = -1,
                                    check_sex = False, check_GFP = False, check_RFP = False, check_morph = False, check_stage = False)
```
Inspect phenotypes of a certain amount of worms over a single plate.
| Parameters  | Type        | Description |
| ----------- | ----------- | ----------- |
|idx_plate    |              PlateIndex object      |     (row and col) of the plate to be screened
|num_worm     |              int                    |     number of worms want to screen
|want_spec_phenotype    |    bool                   |     is there any specific phenotype want to screen for <br /> Ture: get a percentage for the wanted phenotype out of the total number of worms screened can quit when this plate contains a too-low percentage of the phenotypes you wanted, to save time. <br /> False: check phenotypes of interest until reaching the number of worms the user requested. Users can get a distribution of different phenotypes.
|phenotype    |              Phenotype object       |     phenotype wanted, ONLY applicable when want_spec_phenotype is True
|thresh       |              float                  |     percentage threshold above which the screen can quit, ONLY applicable when want_spec_phenotype is True
|check_sex    |              bool                   |     whether check sex, ONLY applicable when want_spec_phenotype is False
|check_GFP    |              bool                   |     whether check GFP, ONLY applicable when want_spec_phenotype is False
|check_RFP    |              bool                   |     whether check RFP, ONLY applicable when want_spec_phenotype is False
|check_morph  |              bool                   |     whether check morphology, ONLY applicable when want_spec_phenotype is False
|check_stage  |              bool                   |     whether check developmental stage, ONLY applicable when want_spec_phenotype is False
|success      |              bool                   |     True: successful execution <br /> False: error occurred or execution failed

## High-level scripts
### CrossStrains
```python
success = WormPicker.CrossStrains(idx_strain_1, idx_strain_2, idx_dest, idx_inter)
```
Perform genetic cross between two strains. Pick worms matching specified phenotypes from two source plates into a destination plate.
| Parameters  | Type        | Description |
| ----------- | ----------- | ----------- |
|idx_strain_1  |           PlateIndex object      |   (row and col) of first source plate/strain
|idx_strain_2  |         PlateIndex object        |   (row and col) of second source plate/strain
|idx_dest      |         PlateIndex object        |   (row and col) of destination plate
|idx_inter     |         PlateIndex object        |   (row and col) of intermediate picking plate
|success       |          bool                    |   True: successful execution <br /> False: error occurred or execution failed

### ScreenPlates
```python
success = WormPicker.ScreenPlates(num_plate, num_wpp, rows)
```
Inspect phenotypes of a certain amount of worms over a set of plates. The screen assumes no specific phenotype want to screen for, and will check all the attributes, i.e., want_spec_phenotype = False and check_sex, check_GFP, check_RFP, check_morph, check_stage are all True referring to [ScreenOnePlate](https://github.com/Zihao-celegans/WormPickerControl/wiki/Documentation#screenoneplate)

| Parameters  | Type        | Description |
| ----------- | ----------- | ----------- |
|num_plate    |           int             |            total number of plates that need to be screened
|num_wpp      |           int             |            number of worms per plate (wpp) to screen
|rows         |           list of int     |            rows containing plates to screen. The script will start screening at the lowest-number row and work in ascending order. You can specify up to 8 rows that contain plates to screen. If you specify a row for screening the script will assume EVERY location in that row contains a plate to screen.
|success      |           bool            |            True: successful execution <br /> False: error occurred or execution failed

### SingleWorms
```python
success = WormPicker.SingleWorms(idx_src, idx_inter, num_worm, rows_dest)
```
Picks worms matching a specified phenotype from a single source plate onto individual destination plates. A single worm per plate. You can specify up to 7 rows into which you will single worms. If you specify a row for singling the script will assume ALL plates in that row (other than the source or intermediate plates) are valid plates to pick the worm to.

| Parameters  | Type        | Description |
| ----------- | ----------- | ----------- |
|idx_src      |           PlateIndex object       |    (row and col) of source plate
|idx_inter    |           PlateIndex object       |    (row and col) of intermediate picking plate
|num_worm     |           int                     |    number of worms to single
|rows_dest    |           list of int             |    rows of plates to single worms into. The script will start singling to the lowest-number row, and will work in ascending order.
|Return       |           bool                    |    True: successful execution <br /> False: error occurred or execution failed
