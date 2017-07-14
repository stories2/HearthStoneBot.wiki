# Setting Guide

## MAC

- Install Hearthstone
- Enter to `~/Library/Preferences/Blizzard/Hearthstone/`
- Make new file name of `log.config`
- Write some data.

```
[Zone]
LogLevel=1
FilePrinting=false
ConsolePrinting=true
ScreenPrinting=false
[Power]
LogLevel=1
FilePrinting=true
ConsolePrinting=true
ScreenPrinting=false
```

- Run hearthstone.

### Realtime log monitoring
```
tail -f LogFileName.log
```

- Check log files at `~/Library/Preferences/Blizzard/Hearthstone/Logs/`