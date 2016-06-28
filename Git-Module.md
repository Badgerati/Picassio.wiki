The git module allows you to clone a remote repository. You can specify the name of a specific branch, and the name you wish to give the directory locally.

If the module finds a directory with the already given names for either the default git-clone name, or the passed `name` property, then these directories will first be backed-up.

If git is not installed on the machine, this module will attempt to install it for you.

* [Properties](#properties)
* [Paint](#paint)
* [Erase](#erase)

### Properties

| Key | Type | Description | Values |
| --- | ---- | ----------- | ------ |
| remote | string | The remote URL for the git repository to clone | - |
| branch | string | [Optional] The name of a branch on the repository to checkout | **[Default]** master |
| path | string | The path at which to clone the repository | - |
| name | string | [Optional] The name of the directory to rename the one git-clone creates for you | - |

### Paint
The following is an example of using the git type in a paint section:

```JSON
{
    "paint": [
        {
            "type": "git",
            "remote": "https://url.to.some/branch.git",
            "branch": "develop",
            "path": "C:\\path\\to\\some\\where",
            "name": "NewBranch"
        }
    ]
}
```

The above will clone the repository found at `https://url.to.some/branch.git`, to the local path specified at `C:\path\to\some\where`. Once cloned, the default directory of `branch` created by git-clone will be renamed to `NewBranch`. Finally, the module will checkout the `develop` branch of the repository.

### Erase
The erase section is similar to the paint section.
