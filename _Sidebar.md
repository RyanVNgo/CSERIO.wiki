## [Home](https://github.com/RyanVNgo/CSERIO/wiki)
 > [Welcome](https://github.com/RyanVNgo/CSERIO/wiki#welcome-to-the-cserio-wiki)

## [Build and Install](https://github.com/RyanVNgo/CSERIO/wiki/Build-and-Install)
 > [Downloading CSERIO](https://github.com/RyanVNgo/CSERIO/wiki/Build-and-Install#downloading-cserio) <br>
 > [Building CSERIO on Unix Systems](https://github.com/RyanVNgo/CSERIO/wiki/Build-and-Install#building-cserio-on-unix-systems)

## [CSERIO Definitions](https://github.com/RyanVNgo/CSERIO/wiki/CSERIO-Definitions)
 > [SER File](https://github.com/RyanVNgo/CSERIO/wiki/CSERIO-Definitions#the-ser-file) <br>
 > [SER File Descriptors](https://github.com/RyanVNgo/CSERIO/wiki/CSERIO-Definitions#ser-file-descriptors) <br>
 > [SER File IO Modes](https://github.com/RyanVNgo/CSERIO/wiki/CSERIO-Definitions#ser-file-io-modes) <br>
 > [Header Descriptors](https://github.com/RyanVNgo/CSERIO/wiki/CSERIO-Definitions#header-descriptors) <br>
 > [Image Descriptors](https://github.com/RyanVNgo/CSERIO/wiki/CSERIO-Definitions#image-descriptors)

## [CSERIO Errors](https://github.com/RyanVNgo/CSERIO/wiki/CSERIO-Errors)

## [Core Routines](https://github.com/RyanVNgo/CSERIO/wiki/Core-Routines)
 > [cserio_verison_number()](https://github.com/RyanVNgo/CSERIO/wiki/Core-Routines#float-cserio_version_numberfloat-version) <br>
 > [ser_open_file()](https://github.com/RyanVNgo/CSERIO/wiki/Core-Routines#int-ser_open_fileserfile-sptr-char-filename-int-mode-int-status) <br>
 > [ser_close_file()](https://github.com/RyanVNgo/CSERIO/wiki/Core-Routines#int-ser_close_fileserfile-sptr-int-status)

## [Header Routines](https://github.com/RyanVNgo/CSERIO/wiki/Header-Routines)
 > [ser_get_hdr_count()](https://github.com/RyanVNgo/CSERIO/wiki/Header-Routines#int-ser_get_hdr_countserfile-sptr-int-rec_count-int-status) <br>
 > [ser_get_idx_record()](https://github.com/RyanVNgo/CSERIO/wiki/Header-Routines#int-ser_get_idx_recordserfile-sptr-void-dest-int-idx-int-status) <br>
 > [ser_get_key_record()](https://github.com/RyanVNgo/CSERIO/wiki/Header-Routines#int-ser_get_key_recordserfile-sptr-void-dest-int-key-int-status)

## [Image Routines](https://github.com/RyanVNgo/CSERIO/wiki/Image-Routines)
 > [ser_get_frame_count()](https://github.com/RyanVNgo/CSERIO/wiki/Image-Routines#int-ser_get_frame_countserfile-sptr-int-frame_count-int-status) <br>
 > [ser_get_frame_dim_size()](https://github.com/RyanVNgo/CSERIO/wiki/Image-Routines#int-ser_get_frame_dim_sizeserfile-sptr-int-size-dim_type-dim-int-status) <br>
 > [ser_get_bytes_per_pixel()](https://github.com/RyanVNgo/CSERIO/wiki/Image-Routines#int-ser_get_bytes_per_pixelserfile-sptr-unsigned-long-bytes_per_pixel-int-status) <br>
 > [ser_get_frame_byte_size()](https://github.com/RyanVNgo/CSERIO/wiki/Image-Routines#int-ser_get_frame_byte_sizeserfile-sptr-unsigned-long-byte_size-int-status) <br>
 > [ser_read_frame()](https://github.com/RyanVNgo/CSERIO/wiki/Image-Routines#int-ser_read_frameserfile-sptr-void-dest-int-idx-int-status)
