To build and run tests within VS Code you need to setup a tasks.json file in the .vscode folder of where the dub.json is located. VS Code allows you to define tasks for a variety of external tools but has the concept of two built in tasks in particular, Build (Shift-Ctrl-B) and Test (Shift-Ctrl-T). 

The file below defines a tasks.json file for DUB that includes a problem matcher for DMD warnings and errors so that VS Code displays the error messages appropriately. Note that the taskName in the file corresponds to the command passed to DUB, thus if you want to bind the Test task to run the application instead, just change the test taskName to 'run'.

```javascript
// Available variables which can be used inside of strings.
// ${workspaceRoot}: the root folder of the team
// ${file}: the current opened file
// ${fileBasename}: the current opened file's basename
// ${fileDirname}: the current opened file's dirname
// ${fileExtname}: the current opened file's extension
// ${cwd}: the current working directory of the spawned process

//A task runner for running DUB to build the application
{
	"version": "0.1.0",

	// Run the dub command to do a build or test
	"command": "dub",

	// The command is a shell script
	"isShellCommand": true,

	// Show the output window only if unrecognized errors occur.
	"showOutput": "silent",
    
    "tasks" : [
        {
            "taskName": "build",
            "isBuildCommand": true,
            "isTestCommand": false,
            "args": [],
            //Pattern match DMD error messages
            "problemMatcher": {
                "owner": "d",
                "fileLocation": ["relative", "${workspaceRoot}"],
                "pattern": {
                    "regexp": "^(.*)\\((\\d+),(\\d+)\\):\\s+(Warning|Error):\\s+(.*)$",
                    "file": 1,
                    "line": 2,
                    "column": 3,
                    "severity": 4,
                    "message": 5
                }
            }
        },
        {
            "taskName": "run",
            "isBuildCommand": false,
            "isTestCommand": true,
            "args": [],
            //Pattern match DMD error messages
            "problemMatcher": {
                "owner": "d",
                "fileLocation": ["relative", "${workspaceRoot}"],
                "pattern": {
                    "regexp": "^(.*)\\((\\d+),(\\d+)\\):\\s+(Warning|Error):\\s+(.*)$",
                    "file": 1,
                    "line": 2,
                    "column": 3,
                    "severity": 4,
                    "message": 5
                }
            }
        }
    ]    
}
```