This will use DynamoDB as a source.

| Field     | Description                                                            | Required |
|-----------|------------------------------------------------------------------------|----------|
| table     | Table name.                                                            |    Yes   |
| key       | Hash key (range keys are not supported).                               |    Yes   |
| endpoint  | Endpoint to be used for the connection.                                |    No    |
| region    | Which region to connect to (default: us-west-1).                       |    No    |
| accessKey | AWS accessKey. Will use default credentials when not set.              |    No    |
| secretKey | AWS secretKey. Will use default credentials when accessKey is not set. |    No    |

Example:
```bash
CONFIGO_SOURCE_0='{"type": "dynamodb", "table": "configs", "key": "myApp"}'
```