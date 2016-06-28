[Cake Build](https://github.com/cake-build/cake "Cake Build") is a C# Script file that can build, deploy, test and much more. This module allows you to call your cake script with ease.

If Cake is not installed on the machine, this module will attempt to install it for you.

* [Properties](#properties)
* [Paint](#paint)
* [Erase](#erase)

### Properties

| Key | Type | Description | Values |
| --- | ---- | ----------- | ------ |
| name | string | [Optional] The name of your cake script | **[Default]** build.cake |
| path | string | The path to where your cake script can be found | - |

### Paint
The following is an example of using the cake type in a paint section:

```JSON
{
    "paint": [
        {
            "type": "cake",
            "name": "build-dev.cake",
            "path": "C:\\path\\to\\some\\where"
        }
    ]
}
```

This will call Cake at the `C:\path\to\some\where` path, running the `build-dev.cake` script.

### Erase
The erase section for the cake module will be identical to the paint section.
