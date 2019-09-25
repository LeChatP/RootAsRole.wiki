# Launch and Debug RootAsRole project

### **WARNING** This project work ONLY on Linux, not WSL, with ext3/4 format partition

## Extensions dependencies
To debug and run this project with VSCode you will need `C/C++` and `C++ Intellisense` extensions

## Configuration files
Here is the `c_cpp_properties.json` file, be warned of the includePath that points to libxml2 library
```JSON
{
    "configurations": [
        {
            "name": "Linux",
            "defines": [
                "_XOPEN_SOURCE",
                "_GNU_SOURCE"
            ],
            "includePath": [
                "/usr/include/libxml2"
            ],
            "cStandard": "c11"
        }
    ],
    "version": 4
}
```

Here is the `task.json` file
```JSON
{
  "tasks": [
    {
      "type": "shell",
      "label": "make",
      "command": "make",
      "args": [
        "debug"
      ],
      "problemMatcher": []
    },
    {
      "type": "shell",
      "label": "make tests",
      "command": "make",
      "args": [
        "build"
      ],
      "problemMatcher": [],
      "options": {
        "cwd": "${workspaceRoot}/tests"
      }
    },
    {
      "type": "shell",
      "label": "make ebpf",
      "command": "make",
      "args": [
        "build"
      ],
      "problemMatcher": [],
      "options": {
        "cwd": "${workspaceRoot}/ebpf"
      }
    },
    {
      "type":"shell",
      "label":"gcc build active file",
      "command": "/usr/bin/gcc",
      "args": ["-g", "-Wall", "${relativeFile}", "-o", "${fileDirname}/${fileBasenameNoExtension}"],
      "problemMatcher": {
        "owner": "cpp",
        "fileLocation": ["relative", "${workspaceRoot}"],
        "pattern": {
            "regexp": "^(.*):(\\d+):(\\d+):\\s+(warning|error):\\s+(.*)$",
            "file": 1,
            "line": 2,
            "column": 3,
            "severity": 4,
            "message": 5
        }
      }
    }
  ],
  "version": "2.0.0"
}
```

Here is the `launch.json` file
Change the "args" in function of what you want to debug
```JSON
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "gcc build and debug sr",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/bin/sr",
            "args": ["-c","echo \"role2-foo-cmd\""],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "environment": [],
            "externalConsole": false,
            "MIMode": "gdb",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ],
            "preLaunchTask": "make",
            "miDebuggerPath": "/usr/bin/gdb",
            "additionalSOLibSearchPath": "/usr/lib/x86_64-linux-gnu/"
        },
        {
            "name": "gcc build and debug capable",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/ebpf/bin/capable",
            "args": ["-c","sudo echo bobo"],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}/ebpf",
            "environment": [],
            "externalConsole": false,
            "MIMode": "gdb",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ],
            "preLaunchTask": "make ebpf",
            "miDebuggerPath": "/usr/bin/gdb",
            "additionalSOLibSearchPath": "/usr/lib/x86_64-linux-gnu/"
        },
        {
            "name": "run Tests",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/tests/bin/runTests",
            "args": [],
            "stopAtEntry": false,
            "cwd": "${cwd}",
            "environment": [],
            "externalConsole": false,
            "MIMode": "gdb",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ],
            "preLaunchTask": "make tests",
            "miDebuggerPath": "/usr/bin/gdb",
            "additionalSOLibSearchPath": "/usr/lib/x86_64-linux-gnu/"
        }
    ]
}
```