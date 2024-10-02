## `float cserio_version_number(float* version);`

* ### Brief
  > Get the current version number of the CSERIO library as a floating point number.
* ### Parameters
  > #### `version` 
  >  * _Type_: `float*`
  >  * _IO_: Input/Output
  >  * _Desc_: Pointer to a floating point number to set as the verison number. This can be `NULL`.
* ### Return
  > _Type_: `float` <br>
  > _Desc_: Floating point number representing the verison number.

************

## `int ser_open_file(serfile** sptr, char* filename, int mode, int* status);`

* ### Brief
  > Open an existing SER file.
* ### Parameters
  > #### `sptr` 
  > * _Type_: `serfile**`
  > * _IO_: Input/Output
  > * _Desc_: Pointer to a `serfile` pointer which will be filled with information regarding the opened SER file.

  > #### `filename`
  > * _Type_: `char*`
  > * _IO_: Input
  > * _Desc_: The root name of the SER file to open.

  > #### `mode`
  > * _Type_: `int`
  > * _IO_: Input
  > * _Desc_: File access mode, either `READONLY` or `READWRITE`

  > #### `status`
  > * _Type_: `int*`
  > * _IO_: Input/Output
  > * _Desc_: Error status value.

* ### Return
  > _Type_: `int` <br>
  > _Desc_: Error status value.

************

## `int ser_close_file(serfile* sptr, int* status);`
* ### Brief
  > Close an opened SER file.
* ### Parameters
  > #### `sptr` 
  > * _Type_: `serfile*`
  > * _IO_: Input/Output
  > * _Desc_: Pointer to a `serfile`.

  > #### `status`
  > * _Type_: `int*`
  > * _IO_: Input/Output
  > * _Desc_: Error status value.

* ### Return
  > _Type_: `int` <br>
  > _Desc_: Error status value.