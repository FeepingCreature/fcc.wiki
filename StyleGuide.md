### The beginnings of a style guide for Neat code.

Recommendations are given short-hand names for reference.

**DRY-1**: Treat any repetitiousness as a code smell. When necessary, don't be afraid to modify the compiler to remove it.

**IMPORT-1**: When importing modules using the grouping syntax `std.(file, time)`, order your imports so that all closing parentheses occur at the end. This helps readability as visual backtracking is not required to figure out the full import path.

Example:
    
    import std.(file, time, lib.(freetype2, opengl.(, sdl))); // good
    import std.(lib.(opengl.(,sdl), freetype2), file, time); // bad
