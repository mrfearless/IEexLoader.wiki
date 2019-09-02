
The projects can be compiled with the [RadASM IDE](http://www.softpedia.com/get/Programming/File-Editors/RadASM.shtml) or manually with just the [Masm32 SDK](http://www.masm32.com/download.htm).

**Requirements:**
- [RadASM IDE](http://www.softpedia.com/get/Programming/File-Editors/RadASM.shtml)
- [Masm32 SDK](http://www.masm32.com/download.htm)

**Building with RadASM IDE**

- Open up the RadASM project file (`*.rap`)
- Select the menu option: 
	- Make -> Compile RC
	- Make -> Assemble
	- Make -> Link
	- or Make -> Build to do all steps at once

**Manual Build Instructions For IEex (`IEex.exe`)**

- Open a command prompt
- Navigate to the appropriate projects folder
- Enter the following commands, one at a time:
```
\MASM32\BIN\RC.EXE /v IEex.rc
```
```
\MASM32\BIN\ML.EXE /c /coff /Cp /nologo /I"\MASM32\INCLUDE" /LIBPATH:"\MASM32\LIB" IEex.asm
```
```
\MASM32\BIN\LINK.EXE /SUBSYSTEM:WINDOWS /RELEASE /VERSION:4.0 /LIBPATH:"\MASM32\LIB" /OUT:"IEex.exe" IEex.obj IEex.res
```

**Manual Build Instructions For IEexDLL (`IEex.dll`)**

- Open a command prompt
- Navigate to the appropriate projects folder
- Enter the following commands, one at a time:
```
\MASM32\BIN\RC.EXE /v IEex.rc
```
```
\MASM32\BIN\ML.EXE /c /coff /Cp /nologo /I"\MASM32\INCLUDE" /LIBPATH:"\MASM32\LIB" IEex.asm
```
```
\MASM32\BIN\LINK.EXE /SUBSYSTEM:WINDOWS /RELEASE /DLL /VERSION:4.0 /LIBPATH:"\MASM32\LIB" /OUT:"IEex.dll" IEex.obj IEex.res
```