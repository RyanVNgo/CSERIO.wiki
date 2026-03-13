# Guidelines

## `serfile` Structure

```C
typedef struct serfile serfile;
```
The `serfile` structure is used by CSERIO to store relevant data about a SER file and 
defines how it should interact with it. Applications must define a pointer to a
`serfile` for every SER file that is to be opened or created. This structure is
initialized when a pointer to this pointer is passed to any of the open or create
routines. Once initialized, the pointer is passed as the first argument to nearly all
other CSERIO. The close routines will handle the closure and deallocation of the 
structure. Applications should not attempt to modify the contents of the structure
or manually allocate/deallocate it.


## Multi-threaded Environments & Multi-open Implementations 
> [!CAUTION]
> CSERIO **does not** support multi-threaded operations or multi-open implementations.
> Multiple threads performing operations with the same `serfile` may result in a
> malformed SER file. If one SER file is opened mulitple times and operations are
> peformed independently on each `serfile`, this may result in a malformed SER file.
> *This is a general precaution as we work on better defining and characterizing the
> behavior.*


## Definitions

A number of symbolic constants are provided to help in usage of CSERIO.

```C
/*-------------------- SER File IO Modes --------------------*/

#define READONLY                            0
#define READWRITE                           1

/*-------------------- Header Symbolic Constants --------------------*/

#define HDR_UNIT_COUNT                      13
#define HDR_SIZE                            178

/* 
 *  Constants that represent the byte length of each header component.
 */
#define FILEID_LEN                          14
#define LUID_LEN                            4
#define COLORID_LEN                         4
#define LITTLEENDIAN_LEN                    4 
#define IMAGEWIDTH_LEN                      4 
#define IMAGEHEIGHT_LEN                     4 
#define PIXELDEPTHPERPLANE_LEN              4 
#define FRAMECOUNT_LEN                      4 
#define OBSERVER_LEN                        40 
#define INSTRUMENT_LEN                      40 
#define TELESCOPE_LEN                       40 
#define DATETIME_LEN                        8 
#define DATETIMEUTC_LEN                     8 

/*  
 *  Byte index position of each header component.
 */
#define FILEID_KEY                          0
#define LUID_KEY                            14
#define COLORID_KEY                         18
#define LITTLEENDIAN_KEY                    22
#define IMAGEWIDTH_KEY                      26
#define IMAGEHEIGHT_KEY                     30
#define PIXELDEPTHPERPLANE_KEY              34
#define FRAMECOUNT_KEY                      38
#define OBSERVER_KEY                        42
#define INSTRUMENT_KEY                      82
#define TELESCOPE_KEY                       122
#define DATETIME_KEY                        162
#define DATETIMEUTC_KEY                     170

/* 
 * Color ID types.
 */
#define MONO                                0
#define BAYER_RGGB                          8
#define BAYER_GRBG                          9
#define BAYER_GBRG                          10
#define BAYER_BGGR                          11
#define BAYER_CYYM                          16
#define BAYER_YCMY                          17
#define BAYER_YMCY                          18
#define BAYER_MYYC                          19
#define RGB                                 100
#define BGR                                 101

/* 
 * Little Endian types.
 */
#define LITTLEENDIAN_TRUE                   1
#define LITTLEENDIAN_FALSE                  0
```


## Character Buffers

Some header read/write routines call for a pointer to a character buffer (`char*`).
These routines operate on the buffer with the expectation that its size is equal
to the size of the header field. These sizes are provided by `cserio.h` and have the 
suffix `_LEN`, namely `FILEID_LEN`, `OBSERVER_LEN`, `INSTRUMENT_LEN`, and 
`TELESCOPE_LEN`. When creating a buffer to pass as an argument for these routines,
it is recommended that you use these lengths provided by CSERIO.

### Example
```C
char fileid[FILEID_LEN];
```
