## A List of Things that can Trip You Up

* Classes are always reference types and need to be allocated with `new`.
That is, `Class class;` will not result in a valid object. Use `Class class = new Class;`.
* Arrays are allocated with `new T[] length`, not `new T[length]`.
* Chars are `"a"`, not `'a'`. All single-character string literals convert to chars.
* `new closure` will currently only allocate its _immediate_ surroundings. When a two-layer context becomes invalid, the closure will crash when trying to access the outer context.
