The hosts module will add or remove entries from your hosts file - typically located at `%WINDIR%\System32\drivers\etc\hosts`

* [Properties](#properties)
* [Paint](#paint)
* [Erase](#erase)

### Properties

| Key | Type | Description | Values |
| --- | ---- | ----------- | ------ |
| ensure | string | Specifies what you want the module to do with the hosts file. | add, remove |
| ip | string | The IP address you wish to map | - |
| hostname | string | The host name you wish to map | - |

### Paint
The following is an example of using the hosts type in a paint section:

```JSON
{
    "paint": [
        {
            "type": "hosts",
            "ensure": "add",
            "ip": "127.0.0.4",
            "hostname": "test.local.com"
        }
    ]
}
```

The above will add the `127.0.0.4 test.local.com` pair into your hosts file.

### Erase
The following is an example of using the hosts type in a erase section:

```JSON
{
    "erase": [
        {
            "type": "hosts",
            "ensure": "remove",
            "ip": "127.0.0.4",
            "hostname": "test.local.com"
        }
    ]
}
```

The above will remove the `127.0.0.4   test.local.com` pair from your hosts file.

If you wish to remove all IP mappings for a particular hostname, then you can use:

```JSON
{
    "erase": [
        {
            "type": "hosts",
            "ensure": "remove",
            "ip": "",
            "hostname": "test.local.com"
        }
    ]
}
```

which will remove all mapping for `test.local.com`.
