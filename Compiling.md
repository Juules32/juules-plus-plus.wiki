# Compiling the engine
The [Makefile](https://github.com/Juules32/juules-plus-plus/blob/main/Makefile) provides an easy way to compile the engine for most operating systems.
It does, however, require that you install the [GCC Compiler](https://gcc.gnu.org/).

# Compiling to WebAssembly
Install emscripten and enter the emscripten command prompt. Instructions [here](https://emscripten.org/docs/getting_started/downloads.html).

When inside the emscripten command prompt, navigate to the repo root folder, then run the following command:
```
make webassembly
```
To see the webpage, spin up a webserver in the `web` directory ([live-server](https://www.npmjs.com/package/live-server) is an easy way to do this).