# fitting_gui.m
This is the main script for parametric fitting of T1, T2/T2*, and ADC data. It is included in ROCKETSHIP as a [submodule](https://git-scm.com/docs/git-submodule), it is part of the [parametric_scripts](https://github.com/petmri/parametric_scripts) github project. If you are missing these files, when you clone ROCKETSHIP use the command: 

`git clone --recursive https://github.com/petmri/ROCKETSHIP.git` 

to clone ROCKETSHIP, this will include the submodule. Alternatively you can clone the [parametric_scripts](https://github.com/petmri/parametric_scripts) project directly.

## Datasets to process
The parametric fitting has the option to queue up many jobs and run the sequentially. "Add Datasets" will add on additional jobs to be run after the first is finished. Each "Dataset" is a separate jobs and it processing will be configured individually.

## Email and CPUs
An email can be sent when all jobs have completed. For this option to work the file the file "email_preferences.txt" must be created an configured. For syntax look at the included file "email_preferences_example.txt". This file specifies a GMail account that the emails will be sent from, and file should be placed in the parametric_scripts folder.
* Email to alert: email address that will be alerted when job is finished
* Number CPUs: Specifies number of Matlab "workers" that will be used to complete the job. Recommended to set to number of cores available for processing.

## Job Information Logging
Specifies what data structures (*.mat files) and what logs to save
* Save text log?: save a *.txt file with the log output for every dataset job
* Email log?: will email log files to email specified above
* Save Data structures log?: Will save the *.mat file will all relevant variables after data processing is finished. Useful for saving the finished data in a format that makes additional processing easy.
* Save batch log?: Saves a log file for the entire batch run, relevant when running multiple dataset jobs
* Select old Data structure: selects a *.mat file from a configured "Dataset" to rerun.

## Files for Dataset #
Select files to processing, only NIFTI format is supported. "Up" "Down" buttons can be used to change file order if multiple files are required (e.g. one file for each FA). Only add multiple files here if they are part of a single fitting, to queue up multiple jobs use the "Add Datasets" option.

## Data Order and Other Parameters
* Data Order: selects what order the Z dimension and the parameter "N" dimension are in for 4D datasets. If the different parameters in seperate files (e.g. one file for each FA), select "X, Y, Z / File".
* TE/TR/FA/TI/B Value list: list the parameter values that were collected for the desired fitting, must be in the same order that they appear in the dataset
* TR: For T1 multi FA only, specify the TR used, in ms
* Only Odd Echoes: For T2/T2* fitting, only uses the odd echoes in the fitting, useful to correct for eddy currents if echoes were collected on positive and negative gradient lobes.
* Fit all voxels: fit a parametric value for each individual voxel in the image
* Output file basename: name of output file


## Fit Type
Specifies the type of fitting to use
* T2 Linear Weighted:
* T2 Exponential:
* T2 Exp + C:
* T2 Linear Fast:

* T1 Multi TR:
* T1 Multi FA Exponential:
* T1 Multi FA Linear:
* T1 Multi TI:

* ADC Linear Weighted: 
* ADC Exponential:
* ADC Linear Simple:
* ADC Linear Fast:

## Estimated r^2 map
To speed up processing, an initial linear fit is performed an the r^2 (coefficient of determination) value is calculated. If the fit has a very low r^2 value, the more time intensive exponential fitting will not be performed. This can accelerate the processing without requiring that the background noise areas be manually removed.
* r^2 threshold: all values with an r^2 value lower than this value will not be fit, not applicable for "linear fast" options. If an estimated r^2 map has been calculated, voxels that will be kept with the current threshold are marked in red.
* Slice: slice of r^2 map that is currently being displayed
* Run/Update Estimate: calculates an r^2 map using the "linear fast" option, this is visualized above and is used to set the r^2 threshold properly