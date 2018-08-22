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