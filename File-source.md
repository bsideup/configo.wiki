This will load a file from the local file system and parse it.

| Field  | Description                                                                                                          | Required |
|--------|----------------------------------------------------------------------------------------------------------------------|----------|
| path   | Path to the file                                                                                                     |    Yes   |
| format | Specifies the format to be used. Values that are allowed include: <ul><li>json</li><li>yaml</li><li>hcl</li><li>toml</li><li>properties</li></ul> |    Yes   |

Example:
```bash
CONFIGO_SOURCE_0='{"type": "file", "path": "/etc/myApp/test.yml", "format": "yaml"}'
```