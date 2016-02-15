This will use Etcd as a source.

| Field      | Description                      | Required |
|------------|----------------------------------|----------|
| endpoints  | Array of endpoints to connect.   |    Yes   |
| prefix     | Which prefix to use.             |    Yes   |
| keepPrefix | When true, will keep prefix.     |    No    |

Example:
```bash
CONFIGO_SOURCE_0='{"type": "etcd", "endpoints": ["http://etcd.corp.com:4001"], "prefix": "myApp/"}'
```