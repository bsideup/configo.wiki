This will use Consul as a source.

| Field   | Description                   | Required |
|---------|-------------------------------|----------|
| address | Where to connect.             |    Yes   |
| prefix  | Will be used in the KV query. |    Yes   |
| scheme  | Scheme to use.                |    No    |

Example:
```bash
CONFIGO_SOURCE_0='{"type": "consul", "address": "consul.prod.corp.com:8500", "prefix": "myAppConfig"}'
```