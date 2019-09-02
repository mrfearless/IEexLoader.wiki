The loader `IEex.exe` will inject the `IEex.dll` into the Infinity Engine game. 

The `IEex.dll` loads the `lua52.dll` and fetches the addresses of specific lua functions. The `IEexLuaInit` function located within `IEex.dll` is called which initializes a new Lua state, registers some internal Lua functions and loads an `M__IEex.lua` file found in the override folder and executes it.

The `IEexLuaInit` function registers the lua `IEex_Init` function with the lua state and sets it to globally visible.

The lua `IEexInit` function in turn registers and sets global visibility to other lua functions defined in `IEex.dll`. These lua functions are then available for usage from within IEex lua files and game script files. The `M__IEex.lua` file initially calls the lua `IEexInit` function.