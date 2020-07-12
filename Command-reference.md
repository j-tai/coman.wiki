## coman run

```
coman
coman r [SOLUTION]
coman run [SOLUTION]
```

Build and run the solution. `SOLUTION` is a path to a source file. If no solution is given, then build and run the most recently modified one.

## coman test

```
coman t [SOLUTION] [TEST ...]
coman test [SOLUTION] [TEST ...]
```

Build and test the solution. `SOLUTION` is a path to a source file. If no solution is given, then use the most recently modified one. `TEST` is the name of a test (the filename without the `.in` or `.out` extension). If no tests are given, then run all available tests.

## coman debug

```
coman d [SOLUTION]
coman debug [SOLUTION]
```

Build the solution in debug mode and launch the configured debugger. `SOLUTION` is a path to a source file. If no solution is given, then use the most recently modified one.

## coman build

```
coman b [SOLUTION]
coman build [SOLUTION ...]
```

Build the solution(s). `SOLUTION` is a path to a source file. If no solutions are given, then build the most recently modified one.

## coman clean

```
coman c [SOLUTION]
coman c --all
coman clean [SOLUTION]
coman clean --all
```

Delete the compiled solution. `SOLUTION` is a path to a source file. If no solution is given, then use the most recently modified one. If `--all` is given, then delete all compiled solutions.