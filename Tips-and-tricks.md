## Compressed test cases

If your test cases are extremely large, then you may compress them with `xz` (this is the only supported format as of now). After compressing them, their file extensions should be `.in.xz` or `.out.xz`. Any input or output file may be compressed independently of the other files; for example, you may compress the input file but not compress the output file.