### Synopsis

Receives messages from the library for output to a log system

### Event Parameters

| Variable | Type | Details |
|----------|------|---------|
| log_t::severity | dpp::loglevel | This contains the log level of the message, e.g. `dpp::ll_debug` or `dpp::ll_info` |
| log_t::message | std::string | The message to be logged |

### Example

```cpp
bot.on_log([](const dpp::log_t & event) {
        /* Print all messages of level 'debug' or higher */
        if (event.severity >= dpp::ll_debug) {
                std::cout << dpp::utility::current_date_time() << " [" << dpp::utility::loglevel(event.severity) << "] " << event.message << "\n";
        }
});
```