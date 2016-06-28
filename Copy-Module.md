The copy module allows you to copy files or directories from one location to another. You can also specify a list of files/folders to include or exclude - file can be excluded by name, or by wild-card extension.

* [Properties](#properties)
* [Paint](#paint)
* [Erase](#erase)

### Properties

| Key | Type | Description | Values |
| --- | ---- | ----------- | ------ |
| from | string | The path from which you wish to copy files or directories | - |
| to | string | The path to which you wish to copy those files or directories | - |
| includeFiles | string array | [Optional] List of file names or extensions you wish to include while copying | - |
| includeFolders | string array | [Optional] List of folder names you wish to include while copying | - |
| excludeFiles | string array | [Optional] List of file names or extensions you wish to exclude while copying | - |
| excludeFolders | string array | [Optional] List of folder names you wish to exclude while copying | - |

### Paint
The following is an example of using the copy type in a paint section:

```JSON
{
    "paint": [
        {
            "type": "copy",
            "from": "C:\\path\\to\\folder",
            "to": "C:\\path\\to\\somewhere",
            "excludeFiles": [ "*.html", "*.js", "package.config" ],
            "includeFolders": [ "src" ]
        }
    ]
}
```

The above will copy files/folders from `C:\path\to\folder` to `C:\path\to\somewhere`. only the contents of the `src` folder will be copied across, and any file with extensions `html` or `js` will be excluded from the copy - the explicit file of `package.config` will also be excluded. The end result will be that the `C:\path\to\somewhere` path will contain a `src` folder.

If you don't specify any of the `includeFolders`, `includeFiles`, `excludeFolders` or `excludeFiles` then everything with from `from` path will be copied into the `to` path.

### Erase
The erase section for the copy module will be identical to the paint section.
