# Setup

[Pre-Setup](https://github.com/HailStorm32/WEST-Lab-Capstone/wiki/Setup-%5BWIP%5D#pre-setup) 


***

## Software

### Pre-Setup
You will need to install the following programs

 - [Git](https://git-scm.com/downloads/win)
 - Python 3.10.11 or greater
 - [Embedded Studio for ARM (legacy)](https://www.segger.com/downloads/embedded-studio/#ESforARM) **version 5.70a**
	 > Needed for the nRF driver
 -   [WaveForms](https://digilent.com/reference/software/waveforms/waveforms-3/start) 
	 > NOTE: Needs to be installed to `C:\Program Files (x86)\Digilent`
 - [Windows Driver for Adalm-Pluto SDR](https://wiki.analog.com/university/tools/pluto/drivers/windows)
   	 > The observatory is currently setup to operate under Windows OS. Future work may be done to adapt to other operatings systems.
     	 NOTE: When using multiple Adalm-Pluto SDRs, the IP addresses of each device must be unique, and are modifiable through the device configuration files. (https://wiki.analog.com/university/tools/pluto/users/customizing)
- [Yepkit Executable](https://www.yepkit.com/products/ykush)
	> NOTE: You need to install the Windows version, it will automatically install to 'C:\Program Files (x86)\YEPKIT LDA'
- [insert other programs]

<br>

### Code Environment
> **NOTE:** Currently only supports Windows

#### 1. Cloning The Repo
This repo uses submodules to pull in the APIs for the different test equipment used in the observatory. To clone the repo, while also setting up the submodules, use the following command:

    git clone --recurse-submodules https://github.com/HailStorm32/WEST-Lab-Capstone.git

#### 2. Run Setup Script
Navigate to the `Code` directory in a terminal (powershell) and run `setup_env.bat`

This script will setup the python virtual environment and directories

After running the script you should now have a `env` directory. 

#### 3.  Running in The Virtual Environment
You can run Python scripts within the virtual environment one of three ways:

##### Entering the ENV
In a Command Prompt terminal, in the `Code` directory, run `env\Scripts\activate` to enter the virtual environment. Any commands ran here will be run using the virtual Python interpreter. 

To leave, run `deactivate`

##### Pointing to the ENV
To run scripts in the environment without entering it, you can use the path to virtual Python interpreter like as follows

    env\Scripts\python.exe path/to/script.py

##### ENV in IDE
You can point your IDE to the virtual Python interpreter, enabling you to run the scripts from the IDE.
The interpreter is located at `Code\env\Scripts\python.exe`

<br>

## Observatory Assembly

[TBD]

