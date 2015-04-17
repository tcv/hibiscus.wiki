The code in the repository is broken up into two parts:

## Reference Programs (eg def ...)
In the main directory are four files that contain the short programs used in running the code.

### file_funcs.py
Contains all the early stage code for reading and modifying individual files.

* Reading Files
* Writing Files
* Rebinning
* Truncating
* Many Types of Flagging
* Converting the timestamp to sidereal time.

### eff_funcs.py
Contains all the code for calculating the transmission efficiency.
This is calculated using secondary files measured with the Vector Network Analyzer


### cal_funcs.py
Contains the code for the calibration process including generating the appropriate arrays (both data and model) and doing least squares fitting.

Also contains the code used to do simple foreground fitting.

### gsm_funcs.py

_Still a work in progress_

Contains the code for creating temperature model data given the GSM model data and the simulated beam data. 

## Running Scripts
In the run_scripts and run_scripts_Karoo directories are the actual scripts that are run in python. 


#Miscellaneous Other files

## Old Code directory
This is the original code I wrote, and can be mostly ignored.

##Calibration Process 
I had started writing a .tex file about the code, but didn't finish, so you can ignore that.