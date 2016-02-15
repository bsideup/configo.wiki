By default, **Configo** will log with WARNING debug level. 

You can change logging level with `CONFIGO_LOG_LEVEL` environment variable. Values that are allowed include: CRITICAL, ERROR, WARNING, NOTICE, INFO, DEBUG.

If logging pattern doesn't suit you, you can change `CONFIGO_LOG_PATTERN` environment variable. See https://godoc.org/github.com/op/go-logging#NewStringFormatter for details. 

Default pattern is:
```awk
%{color}%{time:15:04:05.999} [%{level:.1s}] %{message}%{color:reset}
```