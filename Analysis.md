There are two analysis scripts under the "analysis" folder: ```average_spectrogram_size.py``` and ```compression_diffs.py```.

## ```average_spectrogram_size.py```
### About
This script calculates the average or median file size of a list of files.

### Usage
#### ```list_files_in_dir()```
Pass in a directory as a string, and this function will return a list of the file names within that directory.

#### ```average_file_size()```
Pass in a list of files, and this function will return a float which is the average of the file sizes of each file in the list.

#### ```median_file_size()```
Pass in a list of files, and this function will return a float which is the median of the file sizes of each file in the list.

#### Main Program
Specify a directory in the code and then run the script. Average or median will be printed to stdout.

### How it Works
#### ```list_files_in_dir()```
Uses os.walk() to get list of files.

#### ```average_file_size()```
For every item in the list of files, os.path.getsize() is used to calculate the file size, which is appended to a new list of file sizes. Then, stat.mean() is used to calculate the average of the file size list. This average is returned.

#### ```median_file_size()```
For every item in the list of files, os.path.getsize() is used to calculate the file size, which is appended to a new list of file sizes. Then, stat.median() is used to calculate the median of the file size list. This median is returned.

## ```compression_diffs.py```
### About
Testing code to develop a quantitative method of comparing compressed spectrogram data to uncompressed reference data. Effectively, the values of the two arrays are subtracted from each other. A perfectly lossless compression scheme would return zeros in the important areas of the data, showing no loss of data.

### Usage
#### ```compression_diffs()```
Pass in two arrays, an uncompressed original array of data and a compressed version of the aforementioned data, and this function will return an array with the difference between the two passed arrays.

#### Main Program
Specify two ```psd.txt``` files, an original and a compressed, to compare in the code. Running script will generate a file with the differences between the two, which can be plotted. 

### How it Works
#### ```compression_diffs()```
Since a compressed data array likely has amplitude binning applied to it, it must be scaled up to match the original array. This scale factor is: ```maximum value of reference array / maximum value of compressed array```. Every value in the compressed array is first multiplied by this scale factor.

Next, values in the compressed, scaled array are subtracted from values in the reference array. These new values are stored in an array which is returned by the function.