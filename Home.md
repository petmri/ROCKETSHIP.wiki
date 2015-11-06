Welcome to the ROCKETSHIP wiki!

## ROCKETSHIP Requirements:
* Matlab Version
 - Verified Working: Matlab 2014a, 2014b
 - Will _Not_ Work: Matlab 2011, 2015b (support for 2015b is being worked on)
* Toolboxes:
 - Curve fitting
 - Parallel
 - Statistics
 - Image processing
 - Optimization (currently required for some functions, working to remove this requirement)
* Computer:
 - Some of the processing is very CPU intensive, a modern multi-core (≥4) processor, while not required, helps keep the processing time reasonable (heavily dependent on image matrix size).

## Quick Start
1. Clone ROCKETSHIP `git clone --recursive https://github.com/petmri/ROCKETSHIP.git`
1. Add ROCKETSHIP folder to Matlab path
2. Calculate T1 maps with script `run_parametric.m`
3. Calculate DCE maps with script `run_dce.m`

## Walk throughs
* [[Parametric (T1, T2, ADC fitting) help | fitting_gui.m]]
* [[DCE help | dce.m]]

## Additional Help
This remains a work in progress. If you need help and can't find it here please contact Sam Barnes sabarnes@llu.edu. 

