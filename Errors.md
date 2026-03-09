## Errors

```C
/*-------------------- Core Errors --------------------*/

#define NO_ERROR                            0

#define MEM_ALLOC                           101
#define NULL_SPTR                           102
#define NULL_DEST_BUFF                      103
#define NULL_PARAM                          104

#define EOF_ERROR                           111
#define FREAD_ERROR                         112
#define READ_ERROR                          113

#define WRITE_ON_READONLY                   131

/*-------------------- File Access Errors --------------------*/

#define NULL_PATH                           201
#define FILE_EXISTS                         202
#define FILE_DNE                            203

#define FILE_OPEN_ERROR                     211
#define FILE_CLOSE_ERROR                    212

#define INVALID_STRUCTURE                   222

/*-------------------- Header Routine Errors --------------------*/

#define INVALID_HDR_IDX                     301
#define INVALID_HDR_KEY                     302

#define HDR_WRITE_WARN                      311

#define INVALID_SET_STATE                   321
#define INVALID_SET_VALUE                   322

/*-------------------- Image Routine Errors --------------------*/

#define INVALID_DIM_IDX                     401
#define INVALID_FRAME_IDX                   402
#define INVALID_FRAME_SIZE                  403

#define IMAGE_WRITE_WARN                    411

/*-------------------- Trailer Routine Errors --------------------*/

#define TRAILER_DNE                         501

#define INVALID_TRAILER_ENABLE              511
#define INVALID_TRAILER_IDX                 512

#define TRAILER_CLOSE_WARN                  521

```