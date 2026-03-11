## Primer
There are several implementation/documentation details that should be known/considered 
when using CSERIO routines.
1. The first parameter of nearly all routines is a pointer to a struct of type `serfile`
   and is required for proper functioning.
2. The last parameter of nearly all routines is a pointer to an integer value known as
   `status` that is used to communicate errors. More information on this can be found
   on the [[Errors]] page.
3. Parameters denoted by `(IO)` are considered input-output where the routine is expected
   to modify the contents of the passed parameter. This is the method CSERIO uses to
   return data to the user.
4. Nearly all routines that involve reading or writing to the SER file are buffered. 
   When a file is opened or created, all header and trailer data is read immediately and
   stored in the `serfile`. Following reads and writes occur within the buffer. All changes
   made to the buffer are written to the file upon close (*There may be a change or bypass
   to this mechanism in a future update*).


## Core Routines

### cserio_version_number

```C
/*  @brief  Provides the Major, Minor, and Micro numbers for
 *          the current version of CSERIO.
 *  @param  major       (IO)    - Pointer to Major int.
 *  @param  minor       (IO)    - Pointer to Minor int.
 *  @param  micro       (IO)    - Pointer to Micro int.
 *  @return Void.
 */
void cserio_version_number(int* major, int* minor, int* micro);
```
This method simply exists to provide a more programmatic way of parsing the version
numbers for CSERIO. The arguments for this method can be `NULL`. 


## SER Access Routines

### ser_create_file
```C
/*  @brief  Create a new SER file.
 *
 *  @param  sptr        (IO)    - Pointer to pointer of a serfile.
 *  @param  path        (I)     - File path.
 *  @param  status      (IO)    - Error status.
 *  @return Error Status.
 */
int ser_create_file(serfile** sptr, const char* path, int* status);
```
If the specified path already exists, the routine will fail and exit early. All header
fields of the SER file are initialized to 0 aside from the little endian field which
is set to `LITTLEENDIAN_TRUE == 1`.


### ser_open_file
```C
/*  @brief  Opens existing SER file
 *
 *  @param  sptr        (IO)    - Pointer to a pointer of a serfile.
 *  @param  path        (I)     - SER file path.
 *  @param  mode        (I)     - Access type (READONLY or READWRITE).
 *  @param  status      (IO)    - Error status.
 *  @return Error Status.
 */
int ser_open_file(serfile** sptr, const char* path, int mode, int* status);
```
If the argument passed for `mode` is set to any value beside `READWRITE`, then the routine
will default to `READONLY` and continue. The routine will check the validity of the file
by ensuring the header data correctly aligns with the image data and trailer data if present.
If the data does not align, the file is considered invalid and the routine will fail, close
the file, and exit.


### ser_close_file
```C
/*  @brief  Close SER file
 *
 *  Closes the serfile and frees the structure. Parameter sptr will
 *  be set to NULL.
 *
 *  @param  sptr      (IO)  - Pointer to a serfile.
 *  @param  status    (IO)  - Error status.
 *  @return Error Status.
 */
int ser_close_file(serfile* sptr, int* status);
```
This is one of the few routines in CSERIO that does not exit immediately if `status` is 
non-zero or `!= NO_ERROR`. It ignores the passed value and attempts to close the file
anyway.


## Header Routines

### ser_get_rec_count
```C
/*  @brief  Returns number of records in the header
 *
 *  Note that as of Version 3 SER files, the number of records 
 *  in a header is a constant 13.
 *
 *  @param  sptr        (I)   - Pointer to serfile.
 *  @param  rec_count   (IO)  - Number of records.
 *  @param  status      (IO)  - Error status.
 *  @return Error Status.
 */
int ser_get_rec_count(serfile* sptr, int* rec_count, int* status);
```

### ser_get_file_id
```C
/*  @brief  Get File ID
 *  @param  sptr        (I)     - Pointer to serfile.
 *  @param  file_id     (IO)    - Destination buffer.
 *  @param  status      (IO)    - Error status.
 *  @return Error Status.
 */
int ser_get_file_id(const serfile* sptr, char* file_id, int* status);
```

### ser_get_lu_id
```C
/*  @brief  Get LU ID
 *  @param  sptr        (I)     - Pointer to serfile.
 *  @param  lu_id       (IO)    - Destination buffer.
 *  @param  status      (IO)    - Error status.
 *  @return Error Status.
 */
int ser_get_lu_id(const serfile* sptr, int32_t* lu_id, int* status);
```

### ser_get_color_id
```C
/*  @brief  Get Color ID
 *  @param  sptr        (I)     - Pointer to serfile.
 *  @param  color_id    (IO)    - Destination buffer.
 *  @param  status      (IO)    - Error status.
 *  @return Error Status.
 */
int ser_get_color_id(const serfile* sptr, int32_t* color_id, int* status);
```

### ser_get_little_endian
```C
/*  @brief  Get Litte Endian
 *  @param  sptr            (I)     - Pointer to serfile.
 *  @param  little_endian   (IO)    - Destination buffer.
 *  @param  status          (IO)    - Error status.
 *  @return Error Status.
 */
int ser_get_little_endian(const serfile* sptr, int32_t* little_endian, int* status);
```

### ser_get_image_width
```C
/*  @brief  Get Image Width
 *  @param  sptr            (I)     - Pointer to serfile.
 *  @param  image_width     (IO)    - Destination buffer.
 *  @param  status          (IO)    - Error status.
 *  @return Error Status.
 */
int ser_get_image_width(const serfile* sptr, int32_t* image_width, int* status);
```

### ser_get_image_height
```C
/*  @brief  Get Image Height 
 *  @param  sptr            (I)     - Pointer to serfile.
 *  @param  image_height    (IO)    - Destination buffer.
 *  @param  status          (IO)    - Error status.
 *  @return Error Status.
 */
int ser_get_image_height(const serfile* sptr, int32_t* image_height, int* status);
```

### ser_get_pixel_depth_per_plane
```C
/*  @brief  Get Pixel Depth Per Plane
 *  @param  sptr                    (I)     - Pointer to serfile.
 *  @param  pixel_depth_per_plane   (IO)    - Destination buffer.
 *  @param  status                  (IO)    - Error status.
 *  @return Error Status.
 */
int ser_get_pixel_depth_per_plane(const serfile* sptr, int32_t* pixel_depth_per_plane, int* status);
```

### ser_get_frame_count
```C
/*  @brief  Get Frame Count
 *  @param  sptr        (I)     - Pointer to serfile.
 *  @param  frame_count (IO)    - Destination buffer.
 *  @param  status      (IO)    - Error status.
 *  @return Error Status.
 */
int ser_get_frame_count(const serfile* sptr, int32_t* frame_count, int* status);
```

### ser_get_observer
```C
/*  @brief  Get Observer
 *  @param  sptr        (I)     - Pointer to serfile.
 *  @param  observer    (IO)    - Destination buffer.
 *  @param  status      (IO)    - Error status.
 *  @return Error Status.
 */
int ser_get_observer(const serfile* sptr, char* observer, int* status);
```

### ser_get_instrument
```C
/*  @brief  Get Instrument 
 *  @param  sptr        (I)     - Pointer to serfile.
 *  @param  instrument  (IO)    - Destination buffer.
 *  @param  status      (IO)    - Error status.
 *  @return Error Status.
 */
int ser_get_instrument(const serfile* sptr, char* instrument, int* status);
```

### ser_get_telescope
```C
/*  @brief  Get Telescope
 *  @param  sptr        (I)     - Pointer to serfile.
 *  @param  telescope   (IO)    - Destination buffer.
 *  @param  status      (IO)    - Error status.
 *  @return Error Status.
 */
int ser_get_telescope(const serfile* sptr, char* telescope, int* status);
```

### ser_get_date_time
```C
/*  @brief  Get Date Time
 *  @param  sptr        (I)     - Pointer to serfile.
 *  @param  date_time   (IO)    - Destination buffer.
 *  @param  status      (IO)    - Error status.
 *  @return Error Status.
 */
int ser_get_date_time(const serfile* sptr, int64_t* date_time, int* status);
```

### ser_get_date_time_utc
```C
/*  @brief  Get Date Time UTC
 *  @param  sptr            (I)     - Pointer to serfile.
 *  @param  date_time_utc   (IO)    - Destination buffer.
 *  @param  status          (IO)    - Error status.
 *  @return Error Status.
 */
int ser_get_date_time_utc(const serfile* sptr, int64_t* date_time_utc, int* status);
```

### ser_set_file_id
```C
/*  @brief  Set File ID.
 *  @param  sptr                (I)     - Pointer to serfile.
 *  @param  file_id             (I)     - New File ID (char* string).
 *  @param  status              (IO)    - Error status.
 *  @return Error Status.
 */
int ser_set_file_id(serfile* sptr, const char* file_id, int* status);
```

### ser_set_lu_id
```C
/*  @brief  Set LU ID.
 *  @param  sptr                (I)     - Pointer to serfile.
 *  @param  lu_id               (I)     - New LU ID.
 *  @param  status              (IO)    - Error status.
 *  @return Error Status.
 */
int ser_set_lu_id(serfile* sptr, const int32_t lu_id, int* status);
```

### ser_set_color_id
```C
/*  @brief  Set Color ID.
 *  @param  sptr                (I)     - Pointer to serfile.
 *  @param  color_id            (I)     - New Color ID
 *  @param  status              (IO)    - Error status.
 *  @return Error Status.
 */
int ser_set_color_id(serfile* sptr, const int32_t color_id, int* status);
```

### ser_set_little_endian
```C
/*  @brief  Set Little Endian.
 *  @param  sptr                (I)     - Pointer to serfile.
 *  @param  little_endian       (I)     - New Little Endian
 *  @param  status              (IO)    - Error status.
 *  @return Error Status.
 */
int ser_set_little_endian(serfile* sptr, const int32_t little_endian, int* status);
```

### ser_set_image_width
```C
/*  @brief  Set Image Width.
 *  @param  sptr                (I)     - Pointer to serfile.
 *  @param  image_width         (I)     - New Image Width.
 *  @param  status              (IO)    - Error status.
 *  @return Error Status.
 */
int ser_set_image_width(serfile* sptr, const uint32_t image_width, int* status);
```

### ser_set_image_height
```C
/*  @brief  Set Image Height. 
 *  @param  sptr                (I)     - Pointer to serfile.
 *  @param  image_height        (I)     - New Image Height.
 *  @param  status              (IO)    - Error status.
 *  @return Error Status.
 */
int ser_set_image_height(serfile* sptr, const uint32_t image_height, int* status);
```

### ser_set_pixel_depth_per_plane
```C
/*  @brief  Set Pixel Depth Per Plane.  
 *  @param  sptr                    (I)     - Pointer to serfile.
 *  @param  pixel_depth_per_plane   (I)     - New Pixel Depth Per Plane.  
 *  @param  status                  (IO)    - Error status.
 *  @return Error Status.
 */
int ser_set_pixel_depth_per_plane(serfile* sptr, const int32_t pixel_depth_per_plane, int* status);
```

### ser_set_observer
```C
/*  @brief  Set Observer.
 *  @param  sptr                (I)     - Pointer to serfile.
 *  @param  observer            (I)     - New Observer (char* string).
 *  @param  status              (IO)    - Error status.
 *  @return Error Status.
 */
int ser_set_observer(serfile* sptr, const char* observer, int* status);
```

### ser_set_instrument
```C
/*  @brief  Set Instrument. 
 *  @param  sptr                (I)     - Pointer to serfile.
 *  @param  instrument          (I)     - New Instrument (char* string).
 *  @param  status              (IO)    - Error status.
 *  @return Error Status.
 */
int ser_set_instrument(serfile* sptr, const char* instrument, int* status);
```

### ser_set_telescope
```C
/*  @brief  Set Telescope. 
 *  @param  sptr                (I)     - Pointer to serfile.
 *  @param  telescope           (I)     - New Telescope (char* string).
 *  @param  status              (IO)    - Error status.
 *  @return Error Status.
 */
int ser_set_telescope(serfile* sptr, const char* telescope, int* status);
```

### ser_set_date_time
```C
/*  @brief  Set Date Time. 
 *  @param  sptr                (I)     - Pointer to serfile.
 *  @param  date_time           (I)     - New Date Time.
 *  @param  status              (IO)    - Error status.
 *  @return Error Status.
 */
int ser_set_date_time(serfile* sptr, const int64_t date_time, int* status);
```

### ser_set_date_time_utc
```C
/*  @brief  Set Date Time. 
 *  @param  sptr                (I)     - Pointer to serfile.
 *  @param  date_time_utc       (I)     - New Date Time UTC.
 *  @param  status              (IO)    - Error status.
 *  @return Error Status.
 */
int ser_set_date_time_utc(serfile* sptr, const int64_t date_time_utc, int* status);
```

## Image Routines

### ser_get_number_of_planes
```C
/*  @brief  Get number of planes per frame.
 *  @param  sptr    (I)     - Pointer to serfile.
 *  @param  nop     (IO)    - Destination buffer.
 *  @param  status  (IO)    - Error status.
 *  @return Error status.
 */
int ser_get_number_of_planes(serfile* sptr, int* nop, int* status);
```

### ser_get_bytes_per_pixel
```C
/*  @brief  Returns the number of bytes representing each pixel.
 *
 *  The value returns the total number of bytes to represent
 *  one pixel value. SER files in a multi-plane format like RGB 
 *  or BGR include all color layers in the byte size.
 *
 *  @param  sptr            (I)   - Pointer to serfile.
 *  @param  bytes_per_pixel (IO)  - Pointer to long. 
 *  @param  status          (IO)  - Error status.
 *  @return Error status.
 */
int ser_get_bytes_per_pixel(serfile* sptr, unsigned long* bytes_per_pixel, int* status); 
```

### ser_get_frame_byte_size
```C
/*  @brief  Returns the byte size of a single frame
 *  @param  sptr        (I)   - Pointer to serfile.
 *  @param  byte_size   (IO)  - Pointer to long.
 *  @param  status      (IO)  - Error status.
 *  @return Error status.
 */
int ser_get_frame_byte_size(serfile* sptr, unsigned long* byte_size, int* status);
```

### ser_read_frame
```C
/*  @brief  Read the image frame at the index.
 *  
 *  The entire frame is returned, ensure the dest buffer has the
 *  appropriate capacity. Data between 1-8 bits is NOT shifted 
 *  when data is returned.
 *  
 *  @param  sptr    (I)   - Pointer to serfile.
 *  @param  dest    (IO)  - Pointer to destination buffer.
 *  @param  idx     (I)   - Index of the frame.
 *  @param  status  (IO)  - Error status. 
 *  @return Error Status.
 */
int ser_read_frame(serfile* sptr, void* dest, size_t idx, int* status);
```

### ser_append_frame
```C
/*  @brief  Write image frame at the index.
 *
 *  The byte size of a whole frame is written from data.
 *  Data between 1-8 bits is NOT shifted when the data is written.
 *  If the SER does not have a trailer, nothing is done with timestamp.
 *
 *  @param  sptr        (I)   - Pointer to serfile.
 *  @param  data        (I)   - Pointer to data buffer.
 *  @param  timestamp   (I)   - Timestamp.
 *  @param  status      (IO)  - Error status. 
 *  @return Error Status.
 */
int ser_append_frame(serfile* sptr, const void* data, uint64_t timestamp, int* status);
```

## Trailer Routines

### ser_enable_trailer
```C
/*  @brief Enable the optional timestamp trailer.
 *
 *  Note that this may only be called in the case that there
 *  is no image data present in the SER. Attempts to call
 *  this method after data has been written with no associated
 *  timestamps will result in an error.
 *
 *  @param  sptr    (I)     - Pointer to serfile.
 *  @param  status  (IO)    - Error status.
 *  @return Error Status.
 */
int ser_enable_trailer(serfile* sptr, int* status);
```

### ser_get_timestamp
```C
/*  @brief  Read trailer time stamp at index.
 *  @param  sptr    (I)     - Pointer to serfile.
 *  @param  dest    (IO)    - Pointer to data buffer.
 *  @param  idx     (I)     - Index of time stamp.
 *  @param  status  (IO)    - Error status.
 *  @return Error Status.
 */
int ser_get_timestamp(serfile* sptr, int64_t* dest, size_t idx, int* status);
```
