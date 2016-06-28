The directory module allows you to create, or remove, a directory at a given path. When creating, all directories and sub-directories will be created along the passed path. When removing a directory, only the final directory in the path will be deleted.

* [Properties](#properties)
* [Paint](#paint)
* [Erase](#erase)

### Properties

| Key | Type | Description | Values |
| --- | ---- | ----------- | ------ |
| ensure | string | Specifies if we are creating or removing directories | exists, removed |
| path | string | The path to be created or removed | - |

### Paint
The following is an example of using the directory type in a paint section:

```JSON
{
    "paint": [
        {
            "type": "directory",
            "ensure": "exists",
            "path": "C:\\path\\to\\some\\where"
        }
    ]
}
```

This will create all directories in `C:\path\to\some\where` up to and including `where`.

### Erase
The following is an example of using the directory type in a erase section:

```JSON
{
    "erase": [
        {
            "type": "directory",
            "ensure": "removed",
            "path": "C:\\path\\to\\some"
        }
    ]
}
```

This will delete the final `where` directory in `C:\path\to\some\where`, the parent directories will remain intact.
