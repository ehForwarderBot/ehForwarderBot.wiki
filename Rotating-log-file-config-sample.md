Sample logging configuration to output verbose log to a file.

Replace `/var/log/ehforwarderbot.debug.log` with your choice of path to store the log.

Modified from [Yogesh Yadav and Andreas Haferburg’s answers on Stack Overflow](https://stackoverflow.com/a/59241472), licensed CC BY-SA 4.0.

```yaml
master_channel: ...

slave_channels:
- ...

middlewares:
- ...

logging:
  version: 1
  loggers:
    "":
      level: DEBUG
      handlers:
        - debug_rotating_file_handler
  handlers:
    debug_rotating_file_handler:
      level: DEBUG
      formatter: my_format
      class: logging.handlers.RotatingFileHandler
      filename: /var/log/ehforwarderbot.debug.log
      mode: a
      maxBytes: 1048576
      backupCount: 10
  formatters:
    my_format:
      format: '%(asctime)s-%(levelname)s-%(name)s::%(module)s|%(lineno)s:: %(message)s'
  disable_existing_loggers: false
```