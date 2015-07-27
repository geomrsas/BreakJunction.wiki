The program consists of three parts:
* The main breaking program that determines whether the current should be throttled back, handles the data and saves it to a file.
* The GUI that allows the user to change the settings that break the junction, and plot the data.
* The module [acquisition.py](https://github.com/geomrsas/BreakJunction/blob/version4/acquisition.py) that communicates between the main breaking program and Spanish Acquisition to collect data and set voltages.

The first two parts are contained in the main file [BreakJunction4](https://github.com/geomrsas/BreakJunction/blob/version4/BreakJunction4.py), the second is in its own file [acquisition.py](https://github.com/geomrsas/BreakJunction/blob/version4/acquisition.py).

The GUI uses wxpython and matplotlib which itself is required for Spanish Acquisition, so there is no need to install other prerequisite python modules.

