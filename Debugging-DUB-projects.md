As of version 0.10.13 it is now possible debug DUB projects from the debug button in the toolbar using the vscode debug tools.

It requires a Debugger providing `gdb` as launch target to be installed. A debugger like this can be [code-debug](https://github.com/WebFreak001/code-debug) which can be installed using `ext install webfreak.debug`.

The debugging button only works with gdb and no project arguments. If you wish to use another debugger or other project arguments take a look at the vscode debugging configuration file.

The Code-D debugging button is simply a utility function building the DUB project and then executing gdb with a preset launch configuration. The launch configuration is very minimalistic and only runs the project. The default configuration looks like this:
```json
{
    "type": "gdb",
    "request": "launch",
    "target": "Path to executable determined from dub",
    "cwd": "Current working directory from dub.json or project directory if not set"
}
```

GDB might not work properly on Windows, you can instead compile [Mago-MI](https://github.com/rainers/mago) and use [code-debug](https://github.com/WebFreak001/code-debug) to debug D programs on Windows. The launch configuration is the same as above, just with `"type": "mago-mi"` instead of gdb.

However when using custom configurations you need to compile your project using the build button in the toolbar before starting to debug.