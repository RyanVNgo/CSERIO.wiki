## `int ser_get_frame_count(serfile* sptr, int* frame_count, int* status);`

* ### Brief
  > Get the total number of frames countained in the SER file.

* ### Parameters
  > #### `sptr` 
  > * _Type_: `serfile*`
  > * _IO_: Input/Output
  > * _Desc_: Pointer to a `serfile`.

  > #### `frame_count`
  > * _Type_: `int*`
  > * _IO_: Input/Output
  > * _Desc_: Pointer to integer to set as the frame count.

  > #### `status`
  > * _Type_: `int*`
  > * _IO_: Input/Output
  > * _Desc_: Error status value.

* ### Return
  > _Type_: `int` <br>
  > _Desc_: Error status value.

************

## `int ser_get_frame_dim_size(serfile* sptr, int* size, DIM_TYPE dim, int* status);`

* ## Brief
  > Get the size of a target dimension in pixels count.

* ### Parameters
  > #### `sptr` 
  > * _Type_: `serfile*`
  > * _IO_: Input/Output
  > * _Desc_: Pointer to a `serfile`.

  > #### `size`
  > * _Type_: `DIM_TYPE (int)`
  > * _IO_: Input/Output
  > * _Desc_: Target dimensions. *Refer to CSERIO definitions for dimension types*.

  > #### `dim`
  > * _Type_: `int*`
  > * _IO_: Input
  > * _Desc_: Pointer to integer to set as the size.

  > #### `status`
  > * _Type_: `int*`
  > * _IO_: Input/Output
  > * _Desc_: Error status value.

* ### Return
  > _Type_: `int` <br>
  > _Desc_: Error status value.

************

## `int ser_get_bytes_per_pixel(serfile* sptr, unsigned long* bytes_per_pixel, int* status);`

* ### Brief
  > Get the number of bytes representing each pixel. *Note that this retrieves the byte size necessary to store the whole pixel value including all layers of a multi-layered image (RGB, BGR, etc.).*

* ### Parameters
  > #### `sptr` 
  > * _Type_: `serfile*`
  > * _IO_: Input/Output
  > * _Desc_: Pointer to a `serfile`.

  > #### `bytes_per_pixel`
  > * _Type_: `unsigned long*`
  > * _IO_: Input/Output
  > * _Desc_: Pointer to an unsigned long to assign as the bytes per pixel value.

  > #### `status`
  > * _Type_: `int*`
  > * _IO_: Input/Output
  > * _Desc_: Error status value.

* ### Return
  > _Type_: `int` <br>
  > _Desc_: Error status value.

************

## `int ser_get_frame_byte_size(serfile* sptr, unsigned long* byte_size, int* status);`

* ### Brief
  > Get the byte size of a single frame.

* ### Parameters
  > #### `sptr` 
  > * _Type_: `serfile*`
  > * _IO_: Input/Output
  > * _Desc_: Pointer to a `serfile`.

  > #### `byte_size`
  > * _Type_: `unsigned long*`
  > * _IO_: Input/Output
  > * _Desc_: Pointer to an unsigned long to assign as the frame byte size.

  > #### `status`
  > * _Type_: `int*`
  > * _IO_: Input/Output
  > * _Desc_: Error status value.

* ### Return
  > _Type_: `int` <br>
  > _Desc_: Error status value.

************
## `int ser_read_frame(serfile* sptr, void* dest, int idx, int* status);`

* ### Brief
  > Read a frame from the SER file.

* ### Parameters
  > #### `sptr` 
  > * _Type_: `serfile*`
  > * _IO_: Input/Output
  > * _Desc_: Pointer to a `serfile`.

  > #### `dest`
  > * _Type_: `void*`
  > * _IO_: Input/Output
  > * _Desc_: Pointer to a buffer to store the frame data.

  > #### `idx`
  > * _Type_: `int`
  > * _IO_: Input
  > * _Desc_: Index of the frame to read *(0 based indexing)*.

  > #### `status`
  > * _Type_: `int*`
  > * _IO_: Input/Output
  > * _Desc_: Error status value.

* ### Return
  > _Type_: `int` <br>
  > _Desc_: Error status value.