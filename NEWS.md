# zunpy (development version)

First release.

* A vignette, `vignette("zunpy")`: arrays between R and Python.
* `npy_read()` and `npy_write()` read and write `.npy` and `.npz` files at a
  path, a URL or a connection, bounded by `max_size`; `npy_header()` and
  `npy_names()` take them too. Reading and writing a file are within 10%
  of `readBin()` and `writeBin()`.
* `.npz` archives: `npy_decode()` reads one as a named list (`names` for
  some members), `npy_encode()` writes a named list as one (`compress` for
  DEFLATE), and `npy_names()` lists the members. The directory is checked
  before any member is read, members are inflated no further than their
  declared size, and every member's CRC-32 is checked.
* Structured dtypes (record arrays) read as data frames, one column per
  field or subarray element, and data frames write as record arrays;
  `dtype` can name the dtype of some columns.
* Strings, dates and times, both ways: `S<n>` and `U<n>` read as UTF-8
  character vectors (`strings = "raw"` and `encoding` for `S<n>`) and are
  written from character vectors and factors; `V<n>` reads as a list of raw;
  `datetime64` and `timedelta64` read as `Date`, `POSIXct` (UTC) and
  `difftime`, or as `integer64` counts, and are written from them.
* `npy_encode()` writes an R vector, matrix or array as a `.npy` file in a
  raw vector, byte-identical to `numpy.save()`; `dtype` narrows an integer
  exactly or refuses it and rounds a float to nearest, and `order` chooses Fortran or C order. `npy_dtype()` gives the
  default dtype.
* `npy_decode()` reads a `.npy` file held in a raw vector, in either byte
  order and memory order, with the header checked whole before anything is
  allocated. `npy_header()` reads a header alone.
* The condition classes of `?"zunpy-conditions"` and `zunpy_info()`.
* A URL or file that cannot be opened (an HTTP 404, a file without read
  permission) is `zunpy_io_error`, with the cause as its message, rather
  than a warning followed by a plain error; the connection is closed.
