# Introduction
This program is composed of two simple python scripts that use the **already installed** Spanish Acquisition Module on the dilution fridge computer. As a consequence, you may **NOT** run either (1) more than one instance of the Break Junction Program and/or any instance of Spanish Acquisiton simultaneously. This will possibly result in a GPIB error that will lead you to having restart the GPIB controller/instruments (particularly, the multimeter). 

# Experimental Setup
This program assumes that you are going to be using the left multimeter to read voltage from the preamplifier to measure the current, and the port 0 of the 15 channel voltage source to set the voltage. Using any other instruments will require the modification of the program, specifically, in the file [acquisition.py](https://github.com/geomrsas/BreakJunction/blob/version4/acquisition.py) which governs communication between the main program and Spanish Acquisition.


# Starting the Program
**Before running the program**, ensure all devices in any Spanish Acquisition applications are disconnected,
and then close any Spanish Acquisition applications either GUI/Command Lines.

Ensure that a folder named **BreakJunction4_Data** exists in one directory folder level above the file [BreakJunction4.py](https://github.com/geomrsas/BreakJunction/blob/version4/BreakJunction4.py). This is where the data will be saved in the format **YYYY-MM-DD-HH-MM-SS.csv**.

Open a terminal and cd to the folder containing the file [BreakJunction4.py](https://github.com/geomrsas/BreakJunction/blob/version4/BreakJunction4.py). Run the program using
`python BreakJunction4.py`

This should open the application window containing the controls and plotting frames of the program.

# Operating the Program
It is important to note that the preamplifier modifies the current read in the following way: For each preamplifier setting, there is an associated voltage output offset associated with the preamplifier alone. This is a systematic error and for a preamplifier setting of 10E-3 A/V, the offset output voltage is 0.000556542V. This is taken account into the program itself. The current version of the program does
not take into account the offsets by the other preamplifier settings. As such, unless the program has been modified to do so, **always use 10E-3 A/V when using the program. DO NOT use other preamplifier settings**.

The preamplifier also negates the current, again, the program takes this into account because it requires the 
real value of the current to calculate conductance, get a positive slope, etc.

First, enter the desired settings into the control fields. Use 1 -> 2mV for the voltage increase step, 5 -> 100mV for the voltage decrease step, 400 -> 50 for the sensitivity. The other parameters work fine as their defaults.

Click run to begin the breaking process. While the program is running, you may click end to end the breaking process and set the voltage back to zero. The breaking process also ends when the calculated conductance drops below the specified final conductance. Each breaking process is saved to a different file in the folder specified in the previous section.

**DO NOT QUIT THE PROGRAM WHILE THE BREAKING PROCESS IS RUNNING**

**NOTE** The maximum output of the dilution fridge 15-channel voltage source is about 2.2mA, if you are performing the breaking process on a device, be sure to either
* pre-break the junction below the 2.2mA level, or
* use a voltage source with a higher current output range.