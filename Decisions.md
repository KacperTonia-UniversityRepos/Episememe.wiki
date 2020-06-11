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

# Retrieving files from the API
# Problem
The problem is you can't just insert an `<img src='http://api/files/file-id'/>` in your webpage when the API requires an Authorization header in your request. Although adding such a header to a *fetch* or *axios* API call is easy, `<img>`s or `<video>`s will not use custom headers.

# Solutions
1. Pass an authorization token not in the header, but rather in a cookie - *maybe in the future*
2. Load a file asynchronously, in JS, and then embed it in `src` attribute, using Base64 encoding - *poor performance*
3. **Chosen solution:** obtain a *browse token* asynchronously, then attach it to a URL, like this: `http://api/files/file-id&token=BROWSETOKEN`.
    - The `/files` endpoint would have to accept requests without an Authorization header, and verify if the browse token is valid.
    - ~~What about performance? If the API needs to connect to a database in order to verify the token, every time a file is requested, this could lead to performance issues.~~ Little performance overhead has been seen.
    - A *POST* method has been chosen - *HTTP GET* should not modify system's state, while our application saves a newly issued token to database, and removes expired tokens.

# Tag graph
Usage: inject a `IGraph<Tag>` instance via constructor. `TagGraph`, the class that implements the interface, is responsible for 2 things: providing `IVertex<Tag>` instances and saving changes to database.

## Usage
```
IGraph<Tag> graph = ...;

graph.Add(new Tag {Name = "A", ...});
graph.SaveChanges();              // Among other things, it assigns IDs to all new tags

graph["A"].AddChild(graph["B"]);  // Requires tag IDs to update tag edges
graph.CommitAllChanges();         // Changes are now safely stored in a database
```

## `IVertex<Tag>`
It represents a single vertex in the tag graph. While basically being a wrapper on the `Tag` entity, it allows adding and deleting connections between vertices, via `AddParent()`, `AddChild()`, `DeleteParent()` and `DeleteChild()`.

## Saving changes
The graph interface provides 2 important methods: `SaveChanges()` which internally calls EF Core's `SaveChanges()` method, and `CommitAllChanges()` which finalizes an open transaction.

## Key points
- `IGraph` and `IVertex` can automatically open a transaction when adding nodes (`Tag`) or vertices (`TagConnection`)
- Do not save or commit during read-only operations
- Do not use **successors** and **children** or **ancestors** and **parents** interchangeably. Children and parents of some tag are directly connected to it.

