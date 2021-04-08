# on_log
## Receives messages from the library for output to a log system
### Parameter: `log_t`

| Variable | Type | Details |
|----------|------|---------|
| log_t.severity | dpp::loglevel | This contains the log level of the message, e.g. `dpp::ll_debug` or `dpp::ll_info` |
| log_t.message | std::string | The message to be logged |

