This will execute a command and parse it.

| Field   | Description                                                                                                          | Required |
|---------|----------------------------------------------------------------------------------------------------------------------|----------|
| command | Command to execute                                                                                                   |    Yes   |
| format  | Specifies the format to be used. See [[Supported formats]] |    Yes   |

Example:
```bash
CONFIGO_SOURCE_0='{"type": "shell", "command": "./my-source-plugin | grep MYAPP_", "format": "properties"}'
```