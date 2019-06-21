# Command line interface

*PyImageQualityRanking* software has a rich command line interface that allows fine tuning of the program behavior, from image analysis to ranking method selection and plotting. In this wiki I have attempted to explain the various types of parameters that can be adjusted, to achieve the best possible results.

All the available options in *PyImageQualityRanking* can be easily printed out by
```
$ pyimq.main --help
```
This assumes that you are located in the source code directory that contains the *main.py* file.

Below I try to give a short explanation of the most common options, that are or may be necessary for successfully using *PyImageQualityRanking*. Please look at the *--help* printout, or the *script_options.py* file in the source code, if you do not seem to find what you are looking for.

## Contents
[TOC]


## The main program

The *PyImageQualityRanking* main program is divided into four functional parts: 

1. **file**: analyze a single file, and print the calculated statistics on the screen
2. **directory**: analyze all images in a directory and save the calculated parameters to a csv file
3. **analyze**: process the results from **directory** method
4. **plot**: order the images according to a given parameter (that was calculated at **analyze** stage) and plot a subset of the best and worst images. 

Each of them can be enabled by the --mode parameter, e.g. 

```
$ pyimq.main --mode=directory --mode=analyze
```
It is also possible to concatenate various tasks in a single run, by setting the *--mode* parameter several times, as shown above. 

### File I/O

The file paths in *PyImageQualityRanking* are always relative paths from the working directory. The working directory is defined with **--working-directory** option. If a single file is referred to, the filename is defined with **--file** parameter. For example

```
$ pyimq.main --mode=file --working-directory=/home/sami/data \
--file=image.tif 
```
This command would execute the main program in **file** mode to analyze a single image ```image.tif``` that is located in the ```/home/sami/data``` folder. 

In **directory** mode no **file** parameter is required, but both **analyze** and **plot** modes require the path to a csv data file. If however, all the different tasks are concatenated into a single run, filename is not required, as the data will be generated during the program execution.

At every execution of the program in **directory** or **analyze** mode, a new csv is created to contain the image analysis results. The csv file is located in a sub-folder of the working-directory (the location of the images). This way the images and their analysis results are kept in the same place, to simplify organization. All the results are saved according to date and time of the analysis execution.

#### Regarding image files

There are two command line options for specific types of images:

1. **imagej**: this boolean option allows the interpretation of pixel size information, when ImageJ tiff files are imported. Please make sure that all the images in the directory are in compatible format if enabling this.
2. **rgb-channel**: the image quality ranking methodonly deals with grayscale images. RGB images can be imported as well, but one has to choose a single channel to be used for analysis. The channel cn be chosen by specifying a integer value 0..2

Example:

```
$ pyimq.main --mode=directory --working-directory=/home/sami/data \
--imagej --rgb-channel=1
```
This command assumes all the images in ```/home/sami/data``` to be RGB images in ImageJ tiff format. The Green channel was selected for the analysis. 

#### About file filtering

It is a quite common practice to name similar images with some kind of a filename pattern during data acquisition. For example STED images could be called xxx_sted.tif. If one is interested in only analysing images that contain a common filename pattern, a pattern string can be defined by **--file-filter** parameter.

It is also quite typical in live-cell experiments to observe a single field-of-view for a long period of time. At the beginning the FOV is nearly empty, whereas towards the end, the image is full of detail. If one would desire to only analyze the images that contain a sufficient amount of detail, another file filter, based on the average pixel value in the image can be enabled by **--average-filter** parameter

Example:

```
$ pyimq.main --mode=directory --working-directory=/home/sami/data \ 
--file-filter=_Mon --average-filter=10
```
In this example, only images in the ```/home/sami/data``` directory that have *_Mon* pattern in the filename and average pixel value of 10 or more, will be analyzed. 
 
### Ordering the results    
Execution of the **analyze** function produces a csv data file ```%H-%M-%S_PyIQ_analyze_out.csv```. This file contains all the calculated parameters that are needed to sort the image quality ranking results. 

A typical **plot** command would thus look as follows:

```
$ pyimq.main --mode=plot --working-directory=/home/sami/data \
--file=2015-05-22_PyIQ_output/12-12-12_PyIQ_analyze_out.csv \
--result=fstd --npics=16
```
This would result into opening of the ```/home/sami/data/2015-05-22_PyIQ_output/12-12-12_PyIQ_analyze_out.csv``` file and the sorting of the images according to the fstd (standard-deviation of the power spectrum tail) parameter, as was specified by the **--result** parameter. There are several other options for sorting the results:

1. **fstd**: standard-deviation of power amplitude
2. **fmean**: the average power amplitude
3. **fentropy**: entropy of the power amplitudes
4. **fskew**: skewness of the power amplitude distribution
5. **fkurtosis**: kurtosis (peakedness) of the power amplitude distribution
6. **fcv**: coefficient-of-variation of the power amplitude
7. **fpw**: power accumulation at the highest frequencies 
7. **ientropy**: spatial domain Shannon entropy
8. **average**: average of several parameter above. 

The plot command automatically generates two plots, containing **npics** from the top and the bottom of the ranking. In addition the new ordering is saved to the original datafile. You can also open the datafile directly in a spreadsheet program, which sometimes makes visualizing the results more straightforward -- and you can of course use the data sorting functions in such programs as well for quickly trying several sorting parameters.

### Analysis filters' behavior

There are a few options for fine tuning how the image analysis filters work:

```
$ pyimq.main --mode=directory --working-directory=/home/sami/data \ 
--use-mask --normalize-power --power-averaging=additive
```

- the **--use-mask** argument enables the spatial mask in the Shannon entropy calculation. There is also a second argument **--inverta-mask** that can be used together with the **--use-mask** argument, to flip the mask to select dark regions of the image, instead of bright regions. *The spatial mask is not enabled by default, but it should be used when many different images are compared; if all the images are from the same field-of-view, also the un-masked version works fine.*
- the **--normalize-power** and **--power-averaging** arguments are related to how the one dimensional power spectrum is calculated. By defaul the spectrum is calculated in *additive* manner. *The power normalization is not enabled by default, although it should be used in most cases for optimal results*.
