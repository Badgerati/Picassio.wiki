The command module allows you to explicitly pass some batch script or PowerShell commands. You can specify the prompt of your choice, and any output from the command will be posted to the main console.

* [Properties](#properties)
* [Paint](#paint)
* [Erase](#erase)

### Properties

| Key | Type | Description | Values |
| --- | ---- | ----------- | ------ |
| prompt | string | [Optional] Specifies the type of prompt to run the command | **[Default]** cmd, powershell |
| command | string | The command you wish to be run | - |
| path | string | [Optional] Specifies a path that  at which your command will be run | - |

### Paint
The following is an example of using the command type in a paint section:

```JSON
{
    "paint": [
        {
            "type": "command",
            "prompt": "powershell",
            "command": "New-Item -ItemType Directory NewFolder -Force | Out-Null",
            "path": "C:\\path\\to\\some\\project"
        }
    ]
}
```

This will call the passed command using the PowerShell prompt. The command will be run at the `C:\path\to\some\project` path. Once run, it will create the `NewFolder` directory at that path.

### Erase
The following is an example of using the command type in a erase section:

```JSON
{
    "erase": [
        {
            "type": "command",
            "prompt": "powershell",
            "command": "Remove-Item NewFolder -Force | Out-Null",
            "path": "C:\\path\\to\\some\\project"
        }
    ]
}
```

This will call the passed command using the PowerShell prompt. The command will be run at the `C:\path\to\some\project` path. Once run, it will delete the `NewFolder` directory at that path.
