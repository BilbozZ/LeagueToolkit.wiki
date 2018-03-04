A RAF is a RADS file containing the game client assets. Data contained in an archive is shared in two files that have the same name:
* A TOC file _(example: Archive_1.raf)_ containing only assets information (name, size and offset) but no actual data
* A data file _(example: Archive_1.raf.dat)_ containing only the actual assets data

# File Structure
As written above, a RAF has to be comprised of two files having the same name to be valid:

## Table of contents file (.raf)
### File list
WIP
### Path list
WIP

## Data file (.raf.dat)
The second file _(.raf.dat)_ only contains data (possibly in zlib compressed format) of each file specified in the first file, stored at the specified offset and with the specified size.