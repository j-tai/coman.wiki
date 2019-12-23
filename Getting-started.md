## Setting up a contests folder

First, let's create a directory for your project. Navigate to wherever you want your contests folder to be, and create the folder:

```console
$ mkdir contests
$ cd contests
```

This will be the root directory for your contests. Now, we need to create a `Coman.toml` configuration file to indicate that this is the root of the project directory. For now, an empty one will do:

```console
$ > Coman.toml
```

Okay, now let's create a `src` directory; this is where your code will go.

```console
$ mkdir src
$ cd src
```

That's it—you're done setting up your workspace.

## Compiling and running a program

Let's create a simple C++ program inside `src`. You can name it whatever you want; in this example, we'll name it `add.cpp`. Paste the following code into it:

```c++
#include <stdio.h>

int main() {
    int x, y;
    scanf("%d%d", &x, &y);
    printf("%d\n", x + y);
    return 0;
}
```

Now let's run it! *coman* can determine which file you've most recently edited, and it will run that one automatically. So let's run it!

```console
$ coman
 COMPILE add.cpp
coman: compilation failed: unknown file extension 'cpp'
```

Oops! The reason we got this error message is that we haven't told *coman* how to compile `*.cpp` files. To do so, let's add the following to our `Coman.toml` file we created earlier:

```toml
[languages.cpp]
compile = ["g++", "-O3", "-o", "{build}", "{source}"]
```

Here, we're telling *coman* that the `cpp` file extension should be compiled with the command `g++ -O3 -o {build} {source}`. *coman* will replace `{source}` with the path to the source code and `{build}` with the location that it has designated for the solution's compiled binary.

Let's try running our solution one more time:

```console
$ coman
 COMPILE add.cpp
     RUN add.cpp
5 3
8
```

It works! The program asks the user to type in two numbers (I typed in 5 and 3), and it prints their sum.

## Debugging the program

To debug your solution, simply run `coman debug` or `coman d`:

```console
$ coman d
 COMPILE add.cpp
   DEBUG add.cpp
coman: debugging program failed: no debugger specified for file extension 'cpp'
```

We get a similar error message as before; we haven't told *coman* how to debug a `*.cpp` program. We can tell it to use GDB by adding the following line to our `Coman.toml`, underneath the stuff we added before:

```toml
debug = ["gdb", "{build}"]
```

This tells *coman* that it should run `gdb` with the path to the compiled binary. Indeed, when we run the debugger, GDB opens:

```console
$ coman d
 COMPILE add.cpp
   DEBUG add.cpp
GNU gdb (GDB) 8.3.1
... snip ...
Reading symbols from /home/jtai/contests/build/debug/add.cpp...
(No debugging symbols found in /home/jtai/contests/build/debug/add.cpp)
(gdb)
```

For better performance, we've been compiling with optimizations and without debugging symbols. However, this may make the program more difficult to debug. So, we have to tell *coman* to compile the program differently when debugging. Add the following line to the end of our `Coman.toml`:

```toml
compile_debug = ["g++", "-g", "-o", "{build}", "{source}"]
```

Now, let's try debugging it again.

```console
$ coman d
 COMPILE add.cpp
   DEBUG add.cpp
GNU gdb (GDB) 8.3.1
... snip ...
Reading symbols from /home/jtai/contests/build/debug/add.cpp...
(gdb)
```

Success! You can now debug your program using `coman -D`.

## Adding test cases

We can add test cases inside the `test` folder. In the root of your project, create a folder named `test` (adjacent to `src`):

```console
$ mkdir test
$ cd test
```

Now, inside `test`, create a folder with the same name as your source file, without the file extension. In this case, the folder should be named `add`:

```console
$ mkdir add
$ cd add
```

Inside here, you can create your test cases. For each test case, create an input file named `xxx.in` and a corresponding expected output file named `xxx.out` (where `xxx` can be any name you choose). You can create as many test cases as you like. For example:

```console
$ echo '5 8' > positive.in
$ echo '13' > positive.out
$ echo '3 -5' > negative.in
$ echo '-2' > negative.out
```

In this case, the `positive` test case tests that the input `5 8` results in the program printing `13`. Likewise, the `negative` test case makes sure that the input `3 -5` outputs `-2`.

Let's try testing the program with `coman test` or `coman t`:

```console
$ coman t
 COMPILE add.cpp
    TEST negative: pass 2.98 ms
    TEST positive: pass 2.76 ms
```

All of our tests passed!

## Troubleshooting

Make sure that you are running `coman` inside your project folder (or in any subfolder), similar to how *git* requires you to run it inside a git repository.

Make sure that the configuration file is named exactly `Coman.toml`, with an uppercase C.

Here's what your directory tree should look like:

```
contests/
├── Coman.toml
├── build/
│   └── ...
├── src/
│   └── add.cpp
└── test/
    └── add/
        ├── negative.in
        ├── negative.out
        ├── positive.in
        └── positive.out
```

Here's what your `Coman.toml` should contain (the order of the last three lines doesn't matter):

```toml
[languages.cpp]
compile = ["g++", "-O3", "-o", "{build}", "{source}"]
compile_debug = ["g++", "-g", "-o", "{build}", "{source}"]
debug = ["gdb", "{build}"]
```