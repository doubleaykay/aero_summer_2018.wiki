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