To set up *coman* to run C++ solutions, add the following to your `Coman.toml` file:

```toml
[languages.cpp]
compile = ["g++", "-std=c++11", "-lm", "-O3", "-o", "{build}", "{source}"]
compile_debug = ["g++", "-std=c++11", "-lm", "-g", "-o", "{build}", "{source}"]
debug = ["gdb", "-q", "-tui", "{build}"]
```

This uses GCC to compile C++ solutions and GDB to debug them.

Here are some interesting options you may choose to add to the `compile` and `compile_debug` fields:

* `"-Wall", "-Wextra"` — enable more compiler warnings
* `"-fsanitize=undefined"` — detect certain kinds of undefined behaviour
* `"-DCOMAN"` — create a `COMAN` macro, so you can detect whether your code is being run in *coman* with `#ifdef COMAN`