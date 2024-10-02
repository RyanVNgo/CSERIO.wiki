This page outlines all of the symbolic constants and object types in the `cserio.h` header file. 

************

#### `serfile`
```C
serfile* sptr; /* Pointer to a SER file */
```
The primary type defined C structure that is used by CSERIO is `serfile` which stores relevant information about the SER file to be utilized with the library. Memory is dynamically allocated for the structure with `ser_open_file()` and deallocated with `ser_close_file()`. The `serfile` pointer is passed as the first argument to all CSERIO routines that operate on the SER file. Applications should not attempt to directly access and/or modify data stored in the `serfile` structure.

************

#### `File Constants`
```C
#define SER_EXT        ".ser"
#define SER_EXT_LEN    4
```
File extension of SER files and the length of the extension (dot included).

************



