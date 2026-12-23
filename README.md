## Getting Started

Install a [development build](https://ziglang.org/download/) of
the Zig compiler.  (See the "master" section of the downloads
page.) Sometimes the latest build is not available there;
in that case, you can download it directly from the [build directory](https://ziglang.org/download/index.json).

Verify the installation and build number of `zig` like so:

```
zig version
0.18.0-dev.xxxx+xxxxxxxxx
```

Clone this repository with Git:

```
git clone https://codeberg.org/ziglings/exercises.git ziglings
cd ziglings
```

Then run `zig build` and follow the instructions to begin!

```
zig build
```

Note: The output of Ziglings is the unaltered output from the Zig
compiler. Part of the purpose of Ziglings is to acclimate you to
reading these.

## A Note About Versions

**Hint:** To check out Ziglings for a stable release of Zig, you can use
the appropriate tag.

The Zig language is under very active development. In order to be
current, Ziglings tracks **development** builds of the Zig
compiler rather than versioned **release** builds. The last
stable release was `0.17.0`, but Ziglings needs a dev build with
pre-release version "0.18.0-dev" and a build number at least as high
as that shown in the example version check above.

**Hint**: You can find a summary of breaking changes at the end of this README.

It is likely that you'll download a build which is _greater_ than
the minimum.

Once you have a build of the Zig compiler that works with
Ziglings, they'll continue to work together. But keep in mind
that if you update one, you may need to also update the other.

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
