This will use a Redis hashmap as a source.

| Field | Description                          | Required |
|-------|--------------------------------------|----------|
| uri   | Redis URI for connection.            |    Yes   |
| key   | Redis key (should point to hashmap). |    Yes   |

Example:
```bash
CONFIGO_SOURCE_0='{"type": "redis", "uri": "redis://56.42.168.12:6390/0", "key": "myAppConfig"}'
```