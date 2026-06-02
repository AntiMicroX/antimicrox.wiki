# Collecting Logs

There are 2 ways of collection logs

## Commandline-based

Just run antimicrox with flags describing log level and target filename.

```bash
antimicrox --log-level debug --log-file /my/path/to/antimicrox.log
```

## Using GUI

Just go to `Settings->Advanced` and select log level and target path.

![Collecting logs](imgs/collecting-logs-gui.png)

Press `Ok` and restart app.

After collecting logs you can disable logging by selecting `NONE` as log level.

Before sending bigger log files (>1MB) it is recommend to compress them into `.zip` or `.rar` format
