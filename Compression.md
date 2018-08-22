This folder contains the bulk of the work done over the summer. Every script here compresses or modifies data with the goal of getting down-linked data as small as possible.

## `amp_binning.py`
### About
This script bins data by amplitude, into a smaller bit depth than its original state. Useful for compressing data and writing it into binary. Also gets rid of the need to carry decimal places, a key feature in the compression.

### Usage
#### `bin()`
Pass in a data array and specify the bit depth, saturation low, and saturation high as ints. This function will return a new array with the binned data.

#### Main Program
When running this script from the command line, use the `-i` argument to specify the text file that should be binned. By default, data is saturated from -4 to 4 and is binned into 4 bits, but that can be changed in code. The output file will be in the same directory as the input, and will have `_amp4` appended to its filename.

Ensure that the input file is a `.txt` file with the data, because [numpy.loadtext()](https://docs.scipy.org/doc/numpy-1.13.0/reference/generated/numpy.loadtxt.html) is used to load the data into a numpy array.

### How it Works
#### `bin()`
Using numpy.linspace(), a list `2 ^ bit depth` long in between the saturation low and high values is generated. Then, every item in the provided array is replaced with the corresponding bit depth value if it falls within the ranges of consecutive numbers from numpy.linspace(). If a value in the provided array is below or above the saturation min or max, it is replaced with the min or max bit depth value. The new array of binned values is returned.

## `frequency_binning.py`
### About
This script averages data in specific frequency ranges by a provided factor. This procedure is helpful for marking off frequency ranges that are not important for analysis of collected data, allowing down-linked data to be smaller while retaining important information.

#### `scheme#()`
The four scheme functions in this script are combinations of different averaging factors over different frequency ranges. They were tweaked according to Jim LaBelle's specifications.

### Usage
#### `freq_binning()`
Pass in an array of data (not the full data, but a section that corresponds to the frequency range to be compressed), and specify the compression factor and whether to expand the output or not. This function will return the compressed data.

#### `scheme#()`
Pass in a complete array of data and specify whether or not to expand the output. These functions will return the compressed arrays of data.

### How it Works
#### `freq_binning()`
"Averaging by a factor" in this scenario means that `x` number of values are taken and reduced to `y` number of values, where `x/y = n`, the averaging factor.

First this function ensures that the array passed to it can be averaged by the factor that is specified. That is, it takes the length of the array and divides it by the specified factor. If the result is a non-integer, it stops.

Assuming all is fine, the function loops over every n-long sets of values in the array, each time taking the average of that n-long set of values and appending it to a new compressed array. If "expand" is set to True, then the averaged value is appended n times, instead of once.

At the end, the function checks to make sure the new array is the correct length. If it is, then it returns the array.

#### `scheme#()`
The provided complete data array is reshaped to have the dimensions "# time bins" in the vertical axis, and "# frequency bins" in the horizontal axis. For every time bin, Python array slices are used to select the bins that correspond to the frequency ranges in question. The new arrays formed by these slices are passed to `freq_binning()` to be averaged.

## `log10.py`
### About
Take the log10 of every value in a given data file.

### Usage
#### `log10()`
Pass an array, and this function will return a new array of log10 values.

#### Main Program
Use the `-i` argument in the command line to provide an input `.txt` file. Output will be in the same directory as input, with `_log10` appended to the filename.

### How it Works
#### `log10()`
Uses the numpy.log10() function to take the log10 of every value in the array.

## `sti_intermediate_file.py`
### About
This script takes digital_rf data and processes it to generate spectrogram data. This output data can be compressed or otherwise manipulated.

### Usage
Command line arguments are used to specify the following parameters:

```
"-i", "--input", help="location of drf directory to read from"

"-o", "--output", help="location of directory to output to"

"-n", "--num_fft", help="number of frequency bins (i.e. number of data points in spectra)"

"-c", "--channel", help="drf channel to read from"

"-b", "--bins", help="number of time bins (i.e. number of spectra)"
````

Four text files will be returned: `psd.txt` which is the spectrogram data, `freq.txt` which is the frequency axis data, `vars.txt` which contains variables used in processing that are important for later use (these are saved via Pickle), and `sti_times.txt` which contains time information for the time axis.

### How it Works
The script reads digital_rf data from the given directory, and then processes it using [matplotlib.mlab.psd()](https://matplotlib.org/api/mlab_api.html#matplotlib.mlab.psd). It stores all variables used in processing via Python Pickle. For more information, refer to the Haystack digital_rf script `drf_sti.py`.

## `time_binning.py`
### About
This script averages data by time, using the same averaging method that `frequency_binning.py` does.

### Usage
#### `time_binning()`
Refer to `frequency_binning.py` above. Identical function to `freq_binning()`.

### How it Works
#### `time_scheme#()`
Similar to the frequency averaging schemes, this function takes in a full array of data and reshapes it. But the transpose is taken, so that time bins can be selected for averaging. Everything else functions in a similar manner to the frequency averaging.