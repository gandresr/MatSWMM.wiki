**MatSWMM** is an open-source Matlab, Python, and LabVIEW-based software package for the analysis and design of real-time control (RTC) strategies in urban drainage systems (UDS). MatSWMM includes control-oriented models of UDS, and the storm water management model (SWMM) of the US Environmental Protection Agency (EPA), as well as systematic-system edition functionalities. Furthermore, MatSWMM is also provided with a population-dynamics-based controller for UDS with three of the fundamental dynamics, i.e., the Smith, projection, and replicator dynamics. The simulation algorithm, and a detailed description of the features of MatSWMM are presented in this wiki in order to illustrate the capabilities that the tool has for educational and research purposes.

## Resources

* [Introduction](https://github.com/water-systems/MatSWMM/wiki/Introduction)
* [Functionalities](https://github.com/water-systems/MatSWMM/wiki/Functionalities)
* [Examples](https://github.com/water-systems/MatSWMM/wiki/Examples)

## What is this repository for?

* Project:  SWMM 5.1 Python Toolbox
* Version:  0.0.1
* Date:     06/23/14  
* Author:   Gerardo Andrés Riaño Briceño (Universidad de los Andes - GIAP http://giap.uniandes.edu.co)

This is a python module with basic functions to compute cosimulation processes with SWMM. The main goal of this module is to allow its users to design optimization models and real time control systems, for drainage systems (e.g. It can be used to link SWMM with ArcGIS).

### How do I get set up?

##### MatSWMM for Matlab

* Download the repo
* Select your toolbox DLL depending on your Matlab architecture (32bits or 64bits)
* Save the "swmm.dll" and the "swmm.h" files in the "SWMM Matlab" folder.
* It is done! You can run SWMM from Matlab.

Check the example file, run it and learn its structure to develop a new project with SWMM for Matlab.
Read the documentation of each function for deep understanding.

##### MatSWMM for Python

> 1. Download swmm.py and swmm.dll (Be careful saving the files, both have to be saved in the same folder)
> 2. Import swmm.py 

> ```python

> import swmm
> # Or import everything directly
> from swmm import *
> ```
* You got set up! If you need help read the documentation of the module and its functions.
* Try the demo - example.py.

### Who do I talk to? ###

If you have any doubt or you want to fork the repo for new DLL functions, please send an email to:

* Gerardo Riaño Briceño - ga.riano949@uniandes.edu.co