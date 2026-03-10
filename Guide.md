## CSERIO Definitions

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