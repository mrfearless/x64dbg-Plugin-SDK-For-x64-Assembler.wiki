## Overview

Whats included in the x64dbg Plugin SDK (x64) package:

* JWasm64/HJWasm version of the x64dbg Plugin SDK found in the pluginsdk folder
* RadASM testplugin project as a working example of how to use the x64dbg Plugin SDK
* RadASM template for creating your own x64dbg plugins.
* RadASM code completion files for easy use of the x64dbg Plugin SDK

## x64dbg Plugin SDK For x64 Assembler

The files that comprise this version of the x64dbg Plugin SDK For x64 Assembler are:

* `pluginsdk\include\x64dbgpluginsdk.inc` - _Main include file - see below on how to use._
* `pluginsdk\include\x64dbg.inc` - _x64dbg jwasm style include from x64dbg source files_
* `pluginsdk\include\x64bridge.inc` - _x64bridge jwasm style include from x64dbg bridgemain.h_
* `pluginsdk\include\dbghelp_x64.inc` - _dbghelp_x64 jwasm style include_
* `pluginsdk\include\TitanEngine_x64.inc` - _TitanEngine jwasm style include from TitanEngine.h_
* `pluginsdk\lib\x64dbg.lib` - _x64dbg library from the x64dbg's x64dbg.dll_
* `pluginsdk\lib\x64bridge.lib` - _x64bridge library from the x64dbg's x64bridge.dll_
* `pluginsdk\lib\dbghelp_x64.lib` - _dbghelp_x64 library from x64dbg's dbghelp.dll_
* `pluginsdk\lib\TitanEngine_x64.lib` - _TitanEngine library from x64dbg's TitanEngine.dll_

## Extras

The files that are included in the extra folder are:

* `install.bat` - _Copies the pluginsdk files to your JWasm folders (lib, include)_
* `JwasmApiCall.api` - _RadASM code completion file for api calls (for JWasm64/HJWasm)_
* `JwasmApiConst.api` - _RadASM code completion file for constants (for JWasm64/HJWasm)_
* `JwasmApiStruct.api` - _RadASM code completion file for structures (for JWasm64/HJWasm)_
* `x64dbgplugin.tpl` - _RadASM 64bit x64dbg plugin template for easy project creation_