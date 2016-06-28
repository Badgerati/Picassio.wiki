The NUnit module allows you to run unit, integration or system tests.

* [Properties](#properties)
* [Paint](#paint)
* [Erase](#erase)

### Properties

| Key | Type | Description | Values |
| --- | ---- | ----------- | ------ |
| toolpath | string | Specifies the path to the `nunit-console.exe` tool | - |
| arguments | string | [Optional] Additional arguments that you would like to be passed when NUnit is called | - |
| tests | string array | An array of paths to test DLLs that require testing | - |

### Paint
The following is an example of using the NUnit type in a paint section:

```JSON
{
    "paint": [
        {
            "type": "nunit",
            "toolpath": "C:\\Program Files (x86)\\NUnit 2.6.4\\bin\\nunit-console.exe",
            "arguments": "/include:UnitTest /nologo",
            "tests": [
                "C:\\some\\tests.dll"
            ]
        }
    ]
}
```

This will attempt to run the nunit-console tool at `C:\Program Files (x86)\NUnit 2.6.4\bin` with the arguments of `/include:UnitTest /nologo`. It will run the test DLL found at `C:\some\tests.dll`.

### Erase
The erase section for the NUnit module will be identical to the paint section.
