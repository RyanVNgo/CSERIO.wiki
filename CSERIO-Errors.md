You will notice that nearly all CSERIO library methods have a final parameter called `status`. This parameter (which is an `int*`) is utilized by the functions to communicate to the user of errors that have occured within the function. Additionally, nearly all CSERIO library methods will use the value of `status` as the return value and so, if an error is to occur within the function, `status` will be assigned to a specific error value and that same error value will be return by the function. Those error values are defined in the `cserio.h` header file and are available to the user.

```C
/*-------------------- Core Errors --------------------*/

#define NO_ERROR 0

#define MEM_ALLOC 101
#define NULL_SPTR 102
#define NULL_DEST_BUFF 103
#define NULL_PARAM 104

#define EOF_ERROR 110
#define FREAD_ERROR 111

#define INTERN_CALL_ERROR 201

/*-------------------- File Access Errors --------------------*/

#define NULL_FILENAME 201
#define INVALID_FILENAME 202

#define FILE_OPEN_ERROR 211
#define FILE_CLOSE_ERROR 212

/*-------------------- Header Routine Errors --------------------*/

#define INVALID_HDR_IDX 301
#define INVALID_HDR_KEY 302

/*-------------------- Image Routine Errors --------------------*/

#define INVALID_DIM_IDX 401
#define INVALID_FRAME_IDX 402
```