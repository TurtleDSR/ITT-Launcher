This is the It Takes Two launcher app!

Using the .exe no Java installation is necessary. If you run the jar directly you will need Java 11+.

If you have any issues running message me on discord @TurtleDSR

The injection framework is an open source library on [github](https://github.com/TurtleDSR/haze_mod_lib)

Credit to the authors and contributors of the external libraries used:
  * Jackson Project
  * JNA
  * zip4j
  * UpdateChecker by technicjelle

Thanks to Glint for the icon.

## To build
You must have [Just](https://github.com/casey/just) and [Gradle](https://gradle.org) installed with path variables.
Justfile is designed for git bash on windows. (might work elsewhere but i doubt it)

for release builds use:
```bash
just build
```

for debug builds use either:
```bash
just test
```
or if you dont want it to run immediately:
```bash
just debug
```