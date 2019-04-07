```json
{
    "rules": {
        "devices": {
            ".read": true,
            ".write": true,
            "$uuid": {
                "name": {
                    ".validate": "newData.isString()"
                },
                "timestamp": {
                    ".validate": "newData.isNumber()"
                },
                "token": {
                    ".validate": "newData.isString()"
                },
                "$other": {
                    ".validate": false
                }
            }
        },
        "$other": {
            ".validate": false
        }
    }
}
```