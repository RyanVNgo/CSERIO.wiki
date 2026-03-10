## Integration 
Compile `cserio.c` with your software like any other source file and include the `cserio.h` header like normal.

In very simple cases, you could just include the `cserio.h` header and define `CSERIO_IMPLEMENTATION` before
the include which will define the implementation.
```C
#define CSERIO_IMPLMENTATION
#include "cserio.h"
```


### Example Usage
```C
#define CSERIO_IMPLMENTATION

#include "cserio.h"


int main(void) {
    int status = 0;             /* define and initialize status value */
    serfile* my_ser = NULL;     /* define and initialize pointer to the SER file */

    /* Open an existing SER file */
    ser_open_file(
            &my_ser,
            "/path/saturn_capture.ser",
            READONLY,
            &status
    );

    /* check if routine failed */
    if (status) {
        fprintf(stderr, "Error opening ser: %d\n", status);
        exit(EXIT_FAILURE);
    }

    /* get frame count */
    /* passing address of buffer that the routine will write the frame count to */
    int32_t frame_count = 0;
    ser_get_frame_count(my_ser, &frame_count, &status);

    /* check if routine failed */
    if (status) {
        fprintf(stderr, "Error getting frame count: %d\n", status);
        ser_close_file(my_ser, &status);       /* close the SER file before exiting */
        exit(EXIT_FAILURE);
    }

    /* retrieved frame count */
    printf("Frame count: %d\n", frame_count);

    /* finished; close the SER file */
    ser_close_file(my_ser, &status);

    /* check if routine failed  */
    if (status) {
        fprintf(stderr, "Error closing ser: %d\n", status);
        exit(EXIT_FAILURE);
    }

    return EXIT_SUCCESS;
}
```