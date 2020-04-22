# File storage
In order to abstract an access to file system, the `IFileStorage` interface has been introduced. It's specifics are described below:
- The only thing one using `IFileStorage` should know is that somewhere, in the file system, there is a *root directory* with files in it. The internal structure of the root directory (flat, A-Z subdirectories etc.) is exactly what `IFileStorage` aims to hide.
- The class/method that wants to access a file must provide the file's identifier (a string made of alphanumeric characters).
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

# File identifier
- is a string of alphanumeric characters
- uniquely identifies a file
- is equal to a filename
- it is a Base32 representation of a number that is chosen randomly when a file is to be saved. Chosen character set: a-z and 2-7. The choice is inspired by [RFC 4648](https://tools.ietf.org/html/rfc4648#section-6). However, lowercase will be used instead of uppercase letters.
- Length of the identifier: 8. It should be a good starting point. 8 Base32 characters give roughly 10<sup>12</sup> combinations, which necessitates a use of `long` data type.
- *Why Base32 instead of Base64?* Base64 would be an issue on Windows which is case-insensitive when it comes to filenames.

