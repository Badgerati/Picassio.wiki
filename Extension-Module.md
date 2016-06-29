Due to the way Picassio is designed, you have the ability to create extension psm1 modules. If you wish to create your own module, there are a few things you need to ensure:

* Extension modules must be placed within the `C:\Picassio\Extensions` directory
* The main logic of the extension must be contained within a `Start-Extension($colour, $variables, $credentials)` function
* Before the main logic is executed, the input must be validated in a `Test-Extension($colour, $variables, $credentials)` function
* You may use the Picassio tools via `Import-Module $env:PicassioTools -DisableNameChecking -ErrorAction Stop`
* The $colour passed in is of JSON format
* The $variables passed in are a dictionary

**Note**: whenever you call `-install` (which will also update a current install) on Picassio, extensions will be kept intact. Calling `-reinstall` or `-uninstall` will delete them.

So, let's have an example. Say we want to have a simple echo extension which echos whatever we give it. This would look like:

```PowerShell
# File name: echo.psm1
Import-Module $env:PicassioTools -DisableNameChecking -ErrorAction Stop

function Start-Extension($colour, $variables, $credentials)
{
    # Although tested already, variables could have changed since then
    Test-Extension $colour $variables $credentials

    # Main logic (Write-Message is in the PicassioTools module)
    Write-Message 'Echo text supplied.'
    $text = $colour.text
    Write-Host $test
}

function Test-Extension($colour, $variables, $credentials)
{
    if ([string]::IsNullOrWhiteSpace($colour.text))
    {
        throw 'No text supplied to echo.'
    }
}
```

Here, you'll noticed that we import the Picassio tools module. This module contains some useful tools such as

* Installing software
* Writing messages
* Testing if software is installed
* Backing-up directories
* Running commands via cmd/powershell
* and more

Next, we have the `Start-Extension($colour, $variables, $credentials)` function. This is the main point-of-call for your modules, and any JSON supplied by the user for your extension will be passed through.

We only require that the user supply us with a `text` key in the palette.

Within the function, all we do is retrieve the text via `$colour.text`, and then echo the value using Write-Host.

The Test-Extension function will be called during the initial validation of the passed JSON file. Here, we should be ensuring the correct values are passed, and files/folders exist. In the one above, we simply throw an error if no text is supplied to be echoed.

The palette for this will look like the following:

```JSON
{
    "paint": [
        {
            "type": "extension",
            "extension": "echo",
            "text": "Hello, world!"
        }
    ]
}

```

Here you can see that the type will be `extension`, informing Picassio that it needs to get the module from the extensions - in case people wish to call extension modules with the same name as the core modules.

Then, we have the extension name of `echo`, which is the module to use. Finally there is the text that we wish to echo.

**Note**: Unless you know for absolutely sure that a path will always exist, it may sometimes be best to not validate that a path/file passed exists within Test-Extension, but instead in Start-Extension. For example, checking that a project path exists, but at the point of upfront validation the path doesn't as it hasn't yet been checked-out from Git. Picassio runs validation over all modules first, before even starting to paint/erase, because of this, paths expected may not exist and will cause an error.

Depending on the version of Picassio, during initial upfront validation the `$variables` parameter will contain a key of `__initial_validation__`. If this key is present and has a value of `$true` then the Test-Extension is currently under initial validation; so some paths may not yet exist. If the key is missing or `$false` then it's either an old version, or highly more than likely the Test-Extension is now the one being called from your Start-Extension (so all previous modules have now been executed, and all path 'should' exist).
