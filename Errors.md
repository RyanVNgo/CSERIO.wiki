## Error Handling
Almost every routine in CSERIO communicates an error status value to the user in two ways: as a modification
of the `status` paramater of the routine, and as the return value of the routine.

> [!IMPORTANT]
> The `status` parameter of a routine call  **must be** valid and therefore not NULL. Passing a NULL value 
> for `status` will likely result in a crash.

Nearly all routines that have a `status` parameter 'inherit' the value assigned to `status` and fail immediately
if the value is non-zero or not equal to `NO_ERROR`. This means that a routine will first check the value of
`status` and if non-zero, it assumes an error from an earlier routine occured and had its value passed down. To
minimize the chances for errors or invalid state in the SER file, the routine will fail immediately and will
not alter the `status` value.


## CSERIO Errors
If you're handling error codes, it is suggested to use the mnemonic definitions rather than their actual integer
values. 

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