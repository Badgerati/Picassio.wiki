The email module will send an email - with optional attachments - from some specified email, to a list of other emails (including cc and bcc). The body of your emails may contain HTML, and will be sent as containing HTML so the appear appropriately.

* [Properties](#properties)
* [Paint](#paint)
* [Erase](#erase)

### Properties

| Key | Type | Description | Values |
| --- | ---- | ----------- | ------ |
| host | string | Specifies the name/IP of the SMTP server from which to send your email | - |
| port | integer | [Optional] The port to use when sending your email | **[Default]** 25 |
| subject | string | The subject of your email | - |
| body | string | The body of your email, can contain HTML | - |
| attachments | string array | [Optional] A list of paths to file to be attached | - |
| from | string | The email address your emails will be sent from | - |
| to | string array | An array of emails to which your email will be sent | - |
| cc | string array | [Optional] An array of emails to which your email will be cc'd | - |
| bcc | string array | [Optional] An array of emails to which your email will be bcc'd | - |
| priority | string | [Optional] The priority of your email | **[Default]** Normal, High, Low |
| useSsl | boolean | [Optional] Specifies whether your email should be sent using SSL | **[Default]** false |

### Paint
The following is an example of using the email module to send an email to a group of people:

```JSON
{
    "paint": [
        {
            "type": "email",
            "host": "SMTPSERVER1",
            "port": 25,
            "subject": "This is an example email",
            "body": "Hello, world!",
            "from": "some@email.com",
            "to": [
                "other@email.com",
                "another@email.com"
            ]
        }
    ]
}
```

The above will send an email from `some@email.com` to `other@email.com` and `another@email.com`. It will have a subject and body of `This is an example email` and `Hello, world!` respectively.
The email will be sent from `SMTPSERVER1` on port `25`.

### Erase
The erase section is identical to the paint section.
