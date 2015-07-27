# Introduction
This program is composed of two simple python scripts that use the **already installed** Spanish Acquisition Module on the dilution fridge computer. As a consequence, you may **NOT** run both more than one instance of the Break Junction Program and any instance of Spanish Acquisiton at the same time. This will possibly result in a GPIB error that will lead you to having restart the GPIB controller/instruments (particularly, the multimeter). 

# Experimental Setup
This program assumes that you are going to be using the left multimeter and the port 0 of the 15 channel voltage source. Using any other instruments will require the modification of the program, specifically, in the file [acquisition.py](https://github.com/geomrsas/BreakJunction/blob/version4/acquisition.py) which governs communication between the main program and Spanish Acquisition.


# Starting the Program
**Before running the program**, ensure all devices in any Spanish Acquisition applications are disconnected,
and then close any Spanish Acquisition applications either GUI/Command Lines.

Ensure that a folder named **BreakJunction4_Data** exists in one directory folder level above the file [BreakJunction4.py](https://github.com/geomrsas/BreakJunction/blob/version4/BreakJunction4.py). This is where the data will be saved in the format **YYYY-MM-DD-HH-MM-SS.csv**.

Open a terminal and cd to the folder containing the file [BreakJunction4.py](https://github.com/geomrsas/BreakJunction/blob/version4/BreakJunction4.py). Run the program using
`python BreakJunction4.py`

This should open the application window containing the controls and plotting frames of the program.



# Operating the Program


# Program Code Explained

