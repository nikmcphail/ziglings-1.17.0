## Advanced Usage

It can be handy to check just a single exercise:

```
zig build -Dn=19
```

Or run all exercises, starting from a specific one:

```
zig build -Ds=27
```

Or let Ziglings pick an exercise for you:

```
zig build -Drandom
```

Or skip the build system entirely and interact directly with the
compiler if you're into that sort of thing:

```
zig run exercises/001_hello.zig
```

To get a list of all possible options, run:

```
zig build -h
```

To reset the progress (have it run all the exercises that have already been completed):
```
zig build -Dreset
```
