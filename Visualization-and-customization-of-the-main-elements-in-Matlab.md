If instead of running the Docker containers monolithically one desires to go through the calculations one by one and check individual results or hypothesis, the code can be used directly within the Matlab command line interface. Download and set-up the code repository (http://github.com/vistalab/prfmodel) following the online instructions. In the following sections we introduce the basic instructions to check and modify the elements that take part in  prf-Synthesize.

## Basic Model: complete synthetic BOLD time series
The basic element of the model is a PRFmodel instance, which codifies all the parameters required to synthesize a BOLD time series. 

The code below creates a `PRFmodel` instance called `pm`, and visualizes the default parameters. 
```
pm = prfModel                % Create/visualize the main class and subclasses
DEFAULTS = pm.defaultsTable  % Visualize all default parameters, from all elements
```
The code below will compute and plot the BOLD generated with the default params. 
```
pm.computeBOLD               % Compute the synth BOLD with the default/selected params
pm.plot                      % Plot synthetic BOLD plot with defaults
```

The PRFmodel class contains other subclasses that correspond to the elements used in the creation of the BOLD time series. We don't create anything new below. Just plot the individual components and see the defaults again. 


## Receptive Field

```
pm.RF.plot        % To create a plot of the RF (see Figure 2)
pm.RF             % To visualize RF related default parameters
pm.RF.defaultsGet % Get defaults in table format
```
In the default case, we see in Figure 2 a circular gaussian receptive field, centered in the visual field, and with a diameter of 1 degree of visual angle. 

## Stimulus
```
pm.Stimulus.plot        % Create a plot with the default stimulus (see Figure 2)
pm.Stimulus.toVideo     % Export the Stimuli as a video file
pm.Stimulus.toNifti     % Export Stimuli as a nifti file. 
pm.Stimulus             % Visualize Stimuli related default parameters
pm.Stimulus.defaultsGet % Get defaults in table format
```
## Hemodynamic Response Function (HRF)
```
pm.HRF.plot        % To create individual HRF plots with the default params (Figure 2)
pm.HRF.Types       % To check the list of HRF implementations
pm.HRF             % Visualize HRF related default parameters
pm.HRF.defaultsGet % Get defaults in table format
```
Most of the HRF types are parameterized, so it is possible to generate many more HRFs out of these main types. 

## Noise models

```
pm.Noise.plot         % Plot the noise time series. By default plots spectrum too (Fig 2)
pm.Noise              % Visualize Noise related default parameters
pm.Noise.defaultsGet  % Get defaults in table format
```
The noise model is comprised of various noise elements. Each individual noise component can be visualized setting the amplitude of the rest of elements to zero. 

![Noise components](https://github.com/vistalab/PRFmodel/blob/master/figures/AppendixFig2_CombinedNoise.png)
_**Different noise models and synthetic BOLD signal with noise.**_
_A) White noise and synthetic BOLD with white noise; B) Physiological noise and synthetic BOLD with physiological noise, C) Low frequency drift and synthetic BOLD with low frequency drift, D) All noises combined, H) BOLD with all noise model combined._



