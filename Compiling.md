# Compiling the engine
The [Makefile](https://github.com/Juules32/juules-plus-plus/blob/main/Makefile) provides an easy way to compile the engine for most operating systems.
It does, however, require that you install the [GCC Compiler](https://gcc.gnu.org/).

# Compiling to WebAssembly
Install emscripten and enter the emscripten command prompt. Instructions [here](https://emscripten.org/docs/getting_started/downloads.html).

When inside the emscripten command prompt, navigate to the repo root folder, then run the following command:
```
./emcc -O3 src/web_build.cpp -o web/juules_plus_plus.js -s EXPORTED_FUNCTIONS=_test,_setup,_print_game,_make_move,_find_move -s EXPORTED_RUNTIME_METHODS=ccall,cwrap,UTF8ToString -s MODULARIZE=1 -s WASM=1 -s TOTAL_STACK=512mb
```
> **_NOTE:_** On Windows the tool is called using the slightly different syntax: emcc or em++.
- The `-O3` flag optimizes the performance of the assembled binary.
- The `EXPORTED_FUNCTIONS` indicate which functions (defined in [web_build.cpp](https://github.com/Juules32/juules-plus-plus/blob/main/src/web_build.cpp)) can be used in JavaScript.
- The other flags are more technical. More information [here](https://emscripten.org/docs/tools_reference/emcc.html)