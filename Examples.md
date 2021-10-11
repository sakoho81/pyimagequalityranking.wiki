# PyImageQualityRanking examples

This page contains a couple of usage examples for *PyImageQualityRanking* software. You can download the example image data from [here](https://drive.google.com/drive/folders/0BwyyCzKabei_Y2xFUDdjUlhsNk0?resourcekey=0-Pt4R47t27p_zsF5p1b65jQ&usp=sharing).

## Finding good quality images

The *Dataset_1* contains a mixture of confocal and [STED microsope](https://en.wikipedia.org/wiki/STED_microscopy) images that were acquired as a part of sample preparation optimization protocol. 

You can analyze the dataset by running the following command in the *PyImageQualityRanking* source code directory

```
$ pyimq.main --mode=directory --mode=analyze \
--working-directory=/home/sami/Dataset_1 --file-filter=STED \
--use-mask --normalize-power
```

Please make sure to point the working directory to the location of the *Dataset_1* directory that you downloaded from the link above. The **--file-filter** pics only the STED images from the dataset, as it makes more sense to compare images from one imaging modality. 

As discussed in the [Comman Line Interface](CLI) documentation, the results will be saved into a csv file, named in date-time format, something like ```/home/sami/Dataset_1/2015-05-22_PyIQ_output/12-12-12_PyIQ_analyze_out.csv```

Now you can use the analysis results to sort the image data:

```
$ pyimq.main --mode=plot \
--working-directory=/home/sami/Dataset_1 \
--file-filter=2015-05-22_PyIQ_output/12-12-12_PyIQ_analyze_out.csv
--result=average
```
The program will produce two plot containng a subset of the highest and lowest ranked images, according to the selected ranking parameter. The *average* parameter defaults to calculating the average of Spatial entropy and inverse of the Power spectrum STD; you can change the averaging behavior in the *__main__.py* source file that is located in the *bin* directory of teh pyimq package. You can also try to replace *average* with *fcv* or other [accepted arguments](CLI). Please refer to the result csv file for exact ranking results and parameter values.

It is also possible to run the whole analysis at once:

```
$ pyimq.main --mode=directory --mode=analyze --mode=plot \
--working-directory=/home/sami/Dataset_1 --file-filter=STED \
--use-mask --normalize-power --result=average
```

## Finding out-of-focus images

The *Dataset_2* contains a High-content screening (HCS) time-series, of 300+ phase contrast images. The dataset contains a number of more or less out-of-focus images, which is typical to such automated experiments. The purpose of this example is to show how our ranking tool can be used to find those images. 

You can analyze the dataset with the following command:

```
$ pyimq.main --mode=directory --mode=analyze --mode=plot \
--working-directory=/home/sami/Dataset_2 --normalize-power --result=fstd
```

The analysis uses only one parameter, the frequency domain STD, to rank the images, and thus enabling spatial masking is not necessary here. You will see that the out-of-focus images are clearly at the end of the ranking, and the degree of blurriness correlates well with the ranking value.


