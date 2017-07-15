# Game system setting guide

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
- Check log files at `~/Library/Preferences/Blizzard/Hearthstone/Logs/`

### Realtime log monitoring
```
tail -f LogFileName.log
```

### Log tag list

```
Asset, BattleNet, Ben, Bob, Brian, Cameron, Derek, FaceDownCard, HealthyGaming, Jay, Kyle, LoadingFile, Mike, Net, Packets, Packet, Power, Rachelle, Sound
```

### Reference

[How to see hearthstone log](https://www.reddit.com/r/hearthstone/comments/268fkk/simple_hearthstone_logging_see_your_complete_play/)

# Project setting guide

## MAC

### Using tools list

- Postman
- Pycharm 2017.1.5