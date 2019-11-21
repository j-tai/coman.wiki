To set up *coman* to run Python solutions, add the following to your `Coman.toml` file:

```toml
[languages.py]
run = ["python3", "{build}"]
```

Replace `python3` with `python2` if you would like to use Python 2. Since Python does not require any compilation, no `compile` or `compile_debug` fields are necessary.