# fitting_gui.m
This is the main script for parametric fitting of T1, T2/T2*, and ADC data. It is included in ROCKETSHIP as a [submodule](https://git-scm.com/docs/git-submodule), it is part of the [parametric_scripts](https://github.com/petmri/parametric_scripts) github project. If you are missing these files, when you clone ROCKETSHIP use the command: 

`git clone --recursive https://github.com/petmri/ROCKETSHIP.git` 

to clone ROCKETSHIP, this will include the submodule. Alternatively you can clone the [parametric_scripts](https://github.com/petmri/parametric_scripts) project directly.

## Datasets to process
The parametric fitting has the option to queue up many jobs and run the sequentially. "Add Datasets" will add on additional jobs to be run after the first is finished. Each "Dataset" is a separate jobs and it processing will be configured individually.

## Email and CPUs
An email can be sent when all jobs have completed. For this option to work the file the file "email_preferences.txt" must be created an configured. For syntax look at the included file "email_preferences_example.txt". This file specifies a GMail account that the emails will be sent from, and file should be placed in the parametric_scripts folder.

## Job Information Logging

## Files for Dataset #

## Data Order and Other Parameters

## Fit Type

## Estimated r^2 map