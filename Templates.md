You can use Golang templates to manipulate environment variables. Simply set the environment variable with the value prefixed by `CONFIGO:` and it will be executed (the end result will not include the `CONFIGO:` prefix). Here is an example of this:
```bash
docker run \
  -e CONFIGO_SOURCE_0='{"type": "http", "format": "yaml", "url": "https://my.server.com/common.yaml"}' \
  -e DB_REDIS_URI='CONFIGO:{{or .PAAS_REDIS_URI .REDIS_URI "redis://localhost/0"}}' \
  myAppImage node server.js
```
In this example, we are using the built-in `or` function. This will return the first non-empty argument or the last argument. 

The entire functionality of Go templates is available for use. More information can be found at https://golang.org/pkg/text/template/. 
