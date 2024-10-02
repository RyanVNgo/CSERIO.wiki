This page outlines all of the symbolic constants and object types in the `cserio.h` header file. 

************

### The SER File
```C
serfile* sptr; /* Pointer to a SER file */
```
The primary type defined C structure that is used by CSERIO is `serfile` which stores relevant information about the SER file to be utilized with the library. Memory is dynamically allocated for the structure with `ser_open_file()` and deallocated with `ser_close_file()`. The `serfile` pointer is passed as the first argument to all CSERIO routines that operate on the SER file. Applications should not attempt to directly access and/or modify data stored in the `serfile` structure.

************

### SER File Descriptors
```C
#define SER_EXT        ".ser"
#define SER_EXT_LEN    4
```
File extension of SER files and the length of the extension (dot included).

************

### SER File IO Modes
```C
#define READONLY 0
#define READWRITE 1
```
File access modes.

************

### Header Descriptors
```C
/**
 * Number of header records.
 */
#define HDR_UNIT_COUNT          13

/**
 * Byte length of each header component.
 */
#define FILEID_LEN              14
#define LUID_LEN                4
#define COLORID_LEN             4 
#define LITTLEENDIAN_LEN        4 
#define IMAGEWIDTH_LEN          4 
#define IMAGEHEIGHT_LEN         4 
#define PIXELDEPTHPERPLANE_LEN  4 
#define FRAMECOUNT_LEN          4 
#define OBSERVER_LEN            40 
#define INSTRUMENT_LEN          40 
#define TELESCOPE_LEN           40 
#define DATETIME_LEN            8 
#define DATETIMEUTC_LEN         8 

/**
 * Functionally, the byte index position of the record.
 */
#define FILEID_KEY              0
#define LUID_KEY                14
#define COLORID_KEY             18
#define LITTLEENDIAN_KEY        22
#define IMAGEWIDTH_KEY          26
#define IMAGEHEIGHT_KEY         30
#define PIXELDEPTHPERPLANE_KEY  34
#define FRAMECOUNT_KEY          38
#define OBSERVER_KEY            42
#define INSTRUMENT_KEY          82
#define TELESCOPE_KEY           122
#define DATETIME_KEY            162
#define DATETIMEUTC_KEY         170

/**
 * Color ID types
 */
#define MONO          0
#define BAYER_RGGB    8
#define BAYER_GRBG    9
#define BAYER_GBRG    10
#define BAYER_BGGR    11
#define BAYER_CYYM    16
#define BAYER_YCMY    17
#define BAYER_YMCY    18
#define BAYER_MYYC    19
#define RGB           100
#define BGR           101

/**
 * Little Endian types
 */
#define LITTLEENDIAN_TRUE   1
#define LITTLEENDIAN_FALSE  0
```
Constants that indicate the number of header records, the length of each record in bytes, and the byte offset of each record from the beginning of the file. 

Constants for the unique Color ID codes and the endianness of the data are supplied here as well.

************

### Image Descriptors
```C
typedef int DIM_TYPE;
#define DIM_LAYER  0
#define DIM_WIDTH  1
#define DIM_HEIGHT 2
```
Constants for dimension access and type definitions for these dimensions. Some methods may ask for a `DIM_TYPE` as a parameter, we suggest utilizing these constants in those instances. Otherwise, `DIM_TYPE` is simply a integer.

************

