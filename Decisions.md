# File storage
In order to abstract an access to file system, the `IFileStorage` interface has been introduced. It's specifics are described below:
- The only thing one using `IFileStorage` should know is that somewhere, in the file system, there is a *root directory* with files in it. The internal structure of the root directory (flat, A-Z subdirectories etc.) is exactly what `IFileStorage` aims to hide.
- The class/method that wants to access a file must provide the file's identifier (a string made of alphanumeric characters). ~~It is going to be generated based on the file's hash (probadbly MD5)~~. It is going to be a Base32 representation of a randomly chosen number (unique for each file).
- The interface allows to Create, Read and Delete files. The "U" from "CRUD" was deliberately left out, as it is the project's intent to focus on immutable files.

In the implementation of `IFileStorage` that will be most likely used in Episememe, the root directory will contain a 2 level deep subdirectory structure. For instance, a file "abcdef" will actually be present in the file system as "root-directory/a/b/cdef". It will help avoid a large number of files being stored in a single directory.
```
root-dir/
  a/
    a/
      aau487
  b/
    0/
      b03187
    a/
      bajf8a
```