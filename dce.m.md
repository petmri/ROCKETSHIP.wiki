# dce.m
This is the main script for DCE processing. The DCE processing is broken into four steps: A, B, D, and E.

## Run A
This section loads all of the input images and ROI files, it then calculates the concentration vs. time curves. 

### Input dynamic datasets
Load the dynamic MRI images, usually a series of T1-weighted images. DICOM and NIFTI files are supported. "File Order" selects what order the "Z" dimension and time "t" dimension are.

### Select T1 files ...
* Select AIF/RR: defines what region to get the arterial input function (AIF) or reference region (RR) from the dynamic series. This can be a simple binary mask, with 1 in the AIF/RR region and zero elsewhere; or a T1 map, where the AIF/RR region contains valid T1 values (in ms), and all other regions are zero.
* Select ROI: defines the region where analysis can be performed, is used to mask out uninteresting anatomy and noise regions to save on processing time. This can be a simple binary mask, with 1 in the AIF/RR region and zero elsewhere; or a T1 map, where the AIF/RR region contains valid T1 values (in ms), and all other regions are zero.
* Select T1 map: if "Mask" was chosen for either of the above steps it is necessary to input a T1 map to define the T1 values for the tissues and AIF/RR. Units of ms, if in sec will attempt to auto detect and convert to ms.

Noise handling used for SNR calculation to exclude noisy AIF voxels from analysis. 
* Pick noise file: select binary mask image that defines a region of air that contains only noise.
* Derive noise from corner square: derive noise from top left region of image in a square of defined size.

### Image Parameters
* TR: dynamic series repetition time TR (in ms)
* FA: dynamic series flip angle (in degrees)