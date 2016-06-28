The Vagrant module will call any vagrant command that you specify, on the path passed.

If Vagrant is not installed on the machine, this module will attempt to install it for you.

* [Properties](#properties)
* [Paint](#paint)
* [Erase](#erase)

### Properties

| Key | Type | Description | Values |
| --- | ---- | ----------- | ------ |
| path | string | Specifies a path to where Vagrant should be called | - |
| command | string | You can specify any Vagrant command you want here, such as up, halt, share, etc. | - |

### Paint
The following is an example of using the vagrant type in a paint section:

```JSON
{
    "paint": [
        {
            "type": "vagrant",
            "path": "C:\\path\\to\\some\\where",
            "command": "up"
        }
    ]
}
```

This will call `vagrant up` at the `C:\path\to\some\where` path.

### Erase
The following is an example of using the vagrant type in a erase section:

```JSON
{
    "erase": [
        {
            "type": "vagrant",
            "path": "C:\\path\\to\\some\\where",
            "command": "halt"
        },
        {
            "type": "vagrant",
            "path": "C:\\path\\to\\some\\where",
            "command": "destroy"
        }
    ]
}
```

This will first call `vagrant halt` at the `C:\path\to\some\where` path to ensure the VM has stopped. Finally, it will then call `vagrant destroy` to delete the VM.
