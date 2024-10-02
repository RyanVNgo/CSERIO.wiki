## `int ser_get_hdr_count(serfile* sptr, int* rec_count, int* status);`

* ### Brief
  > Get the number of records in the header. *Since as of Version 3 SER files, there are always exactly 13 header records. This method primarily exists in the scenario that the record count becomes variable.*

* ### Parameters
  > #### `sptr` 
  > * _Type_: `serfile*`
  > * _IO_: Input/Output
  > * _Desc_: Pointer to a `serfile`.

  > #### `rec_count`
  > * _Type_: `int*`
  > * _IO_: Input/Output
  > * _Desc_: Pointer to integer to set as record count.

  > #### `status`
  > * _Type_: `int*`
  > * _IO_: Input/Output
  > * _Desc_: Error status value.

* ### Return
  > _Type_: `int` <br>
  > _Desc_: Error status value.

************

## `int ser_get_idx_record(serfile* sptr, void* dest, int idx, int* status);`

* ### Brief
  > Return the header data stored at the target index. Note that the method retrieves the whole data block of the record in the exact size it is stored in the file.

* ### Parameters
  > #### `sptr` 
  > * _Type_: `serfile*`
  > * _IO_: Input/Output
  > * _Desc_: Pointer to a `serfile`.

  > #### `dest`
  > * _Type_: `void*`
  > * _IO_: Input/Output
  > * _Desc_: Pointer to a buffer to store the record data.

  > #### `idx`
  > * _Type_: `int`
  > * _IO_: Input
  > * _Desc_: Index of the record.

  > #### `status`
  > * _Type_: `int*`
  > * _IO_: Input/Output
  > * _Desc_: Error status value.

* ### Return
  > _Type_: `int` <br>
  > _Desc_: Error status value.

************

## `int ser_get_key_record(serfile* sptr, void* dest, int key, int* status);`


* ### Brief
  > Return the header data stored at the the header key. Note that the method retrieves the whole data block of the record in the exact size it is stored in the file.

* ### Parameters
  > #### `sptr` 
  > * _Type_: `serfile*`
  > * _IO_: Input/Output
  > * _Desc_: Pointer to a `serfile`.

  > #### `dest`
  > * _Type_: `void*`
  > * _IO_: Input/Output
  > * _Desc_: Pointer to a buffer to store the record data.

  > #### `key`
  > * _Type_: `int`
  > * _IO_: Input
  > * _Desc_: Key of the record. *Refer to the CSERIO definitions for these constants.*

  > #### `status`
  > * _Type_: `int*`
  > * _IO_: Input/Output
  > * _Desc_: Error status value.

* ### Return
  > _Type_: `int` <br>
  > _Desc_: Error status value.

