# IO-EXTRA

The io-extra gem adds both singleton and instance methods to Ruby's `IO` class.

This library is a C extension. It is supported on Unix platforms only. Support for OSX is limited. This library will not work on MS Windows. Please see the win32-nio gem for a library instead.

### IO.closefrom(lowfd)

This is a wrapper around the `closefrom()` C function. From the man page:

The closefrom() system call deletes all open file descriptors greater than or equal to `lowfd` from the per-process object reference table. Any errors encountered while closing file descriptors are ignored.

```
  # Close all file descriptors from 3 up.
  IO.closefrom(3)
```

### IO.fdwalk(lowfd)

This is a wrapper around the `fdwalk()` C function. It walks over all open file descriptors for the current process, starting at the `lowfd` value you pass as an argument.

```
# Inspect all the open handles
  IO.fdwalk(0){ |handle|
    puts "=" * 40 
    p handle
    p handle.fileno
  }
```