# IO-EXTRA

The io-extra gem adds both singleton and instance methods to Ruby's `IO` class.

This library is a C extension. It is supported on Unix platforms only. Support for OSX is limited. This library will not work on MS Windows, though the win32-nio gem does have a method similar to `writev`.

### IO.closefrom

This is a wrapper around the `closefrom(2)` C function. From the man page:

The closefrom() system call deletes all open file descriptors greater than or equal to lowfd from the per-process object	reference table. Any errors encountered	while closing file descriptors are ignored.

```
  # Close all file descriptors from 3 up.
  IO.closefrom(3)
```
