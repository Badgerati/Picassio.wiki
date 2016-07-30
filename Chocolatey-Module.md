The Chocolatey module will install software using [Chocolatey](https://chocolatey.org "Chocolatey"), an open source software package manager for Windows. The module will allow you to install, upgrade or uninstall software that can be found as a [package on Chocolatey](https://chocolatey.org/packages "packages"). The software name that you supply, will be the software tag that you would use to install it via Chocolatey.

For example, if you wish to install NotePad++ using Chocolatey, then the command you run would be:

```shell
choco install nodepadplusplus.install
```

The `notepadplusplus.install` is the tag that you would supply to Picassio. You can see this in the paint example below.

If Chocolatey is not installed on the machine, this module will attempt to install it for you.

* [Properties](#properties)
* [Paint](#paint)
* [Erase](#erase)

### Properties

| Key | Type | Description | Values |
| --- | ---- | ----------- | ------ |
| ensure | string | Specifies what you want the module to do with the software. (The module will run upgrade instead of install if it detects you passed a later version) | install, uninstall |
| ignoreFailure | boolean | [Optional] Specifies whether non-zero exit codes from Chocolatey should be ignored - such as software that needs a restart | **[Default]** false |
| software | key-value pair list | This is a list of key-value pairs, where the key is the software Chocolatey tag and the value is the version. If the value is left blank, then 'latest' is used instead | - |

### Paint
The following is an example of using the Chocolatey type in a paint section:

```JSON
{
    "paint": [
        {
            "type": "chocolatey",
            "ensure": "install",
            "software": {
                "git.install": "latest",
                "notepadplusplus.install": "6.8.8"
            }
        }
    ]
}
```

The above will run the install command on Chocolatey to install `git` and `NotePad++`. Git will be installed to the latest version available, whilst NotePad++ will have v6.8.8 installed. If later on you wish to upgrade NotePad++ to the latest version, you could then use the following:

```JSON
{
    "paint": [
        {
            "type": "chocolatey",
            "ensure": "install",
            "software": {
                "notepadplusplus.install": "latest"
            }
        }
    ]
}
```

The module is clever enough to work out that the version is greater than the one currently installed, therefore it will instead run the upgrade Chocolatey command on NotePad++.

**Note**: If you try to downgrade to a lower version, you **will** need to first uninstall the software first, then install to the specific version you require.

### Erase
The following is an example of using the Chocolatey type in a erase section:

```JSON
{
    "erase": [
        {
            "type": "chocolatey",
            "ensure": "uninstall",
            "ignoreFailure": true,
            "software": {
                "git.install": "",
                "notepadplusplus.install": ""
            }
        }
    ]
}
```

The above snippet will uninstall both `git` and `NotePad++`, any failures that may occur are ignored. Because you're uninstalling the software, the version is not required.
