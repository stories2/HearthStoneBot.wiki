# Tag Names

-------------------------------------------

## PLAYSTATE

Give up, lose, win game detect.

### Log

```
2017-07-15 11:42:34.804: [Power] GameState.DebugPrintPower() - TAG_CHANGE Entity=나부기 tag=PLAYSTATE value=LOST
2017-07-15 11:42:34.804: [Power] GameState.DebugPrintPower() - TAG_CHANGE Entity=stories2 tag=PLAYSTATE value=WON
```

#### Entity

- Target object.

#### value

- Value that based on tag.

-------------------------------------------

## NUM_TURNS_IN_PLAY

### Log

```
2017-07-20 12:18:09.037: [Power] GameState.DebugPrintPower() - BLOCK_START BlockType=TRIGGER Entity=그림자폭풍 EffectCardId= EffectIndex=1 Target=0
2017-07-20 12:18:09.037: [Power] GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=가로쉬 헬스크림 id=66 zone=PLAY zonePos=0 cardId=HERO_01 player=2] tag=NUM_TURNS_IN_PLAY value=1
2017-07-20 12:18:09.037: [Power] GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=방어도 증가! id=67 zone=PLAY zonePos=0 cardId=CS2_102 player=2] tag=NUM_TURNS_IN_PLAY value=1
2017-07-20 12:18:09.038: [Power] GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=안두인 린 id=64 zone=PLAY zonePos=0 cardId=HERO_09 player=1] tag=NUM_TURNS_IN_PLAY value=1
2017-07-20 12:18:09.038: [Power] GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=하급 치유 id=65 zone=PLAY zonePos=0 cardId=CS1h_001 player=1] tag=NUM_TURNS_IN_PLAY value=1
2017-07-20 12:18:09.038: [Power] GameState.DebugPrintPower() -     TAG_CHANGE Entity=그림자폭풍 tag=RESOURCES value=1
2017-07-20 12:18:09.038: [Power] GameState.DebugPrintPower() -     TAG_CHANGE Entity=그림자폭풍 tag=NUM_CARDS_DRAWN_THIS_TURN value=0
2017-07-20 12:18:09.038: [Power] GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=NEXT_STEP value=MAIN_START_TRIGGERS
2017-07-20 12:18:09.038: [Power] GameState.DebugPrintPower() - BLOCK_END
```

#### Entity

- target object.

-------------------------------------------

## STEP

### Log

```
INFO:root:2017-07-20 12:17:45 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: BEGIN_MULLIGAN)
.
.
.
INFO:root:2017-07-20 12:18:12 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: MAIN_START_TRIGGERS)
INFO:root:2017-07-20 12:18:12 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: MAIN_START)
INFO:root:2017-07-20 12:18:14 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: MAIN_ACTION)
INFO:root:2017-07-20 12:18:29 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: MAIN_END)
INFO:root:2017-07-20 12:18:29 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: MAIN_CLEANUP)
INFO:root:2017-07-20 12:18:29 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: MAIN_NEXT)
INFO:root:2017-07-20 12:18:29 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: MAIN_READY)
.
.
.
INFO:root:2017-07-20 12:24:24 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: MAIN_START_TRIGGERS)
INFO:root:2017-07-20 12:24:24 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: MAIN_START)
.
.
.
INFO:root:2017-07-20 12:24:25 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: MAIN_ACTION)
INFO:root:2017-07-20 12:24:35 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: MAIN_COMBAT)
INFO:root:2017-07-20 12:24:35 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: MAIN_ACTION)
INFO:root:2017-07-20 12:24:35 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: MAIN_COMBAT)
INFO:root:2017-07-20 12:24:36 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: MAIN_ACTION)
INFO:root:2017-07-20 12:24:39 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: MAIN_END)
INFO:root:2017-07-20 12:24:39 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: MAIN_CLEANUP)
INFO:root:2017-07-20 12:24:39 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: MAIN_NEXT)
INFO:root:2017-07-20 12:24:39 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: MAIN_READY)
.
.
.
INFO:root:2017-07-20 12:28:53 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: MAIN_COMBAT)
.
.
.
INFO:root:2017-07-20 12:28:53 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: FINAL_WRAPUP)
INFO:root:2017-07-20 12:28:53 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: FINAL_GAMEOVER)
INFO:root:2017-07-20 12:28:53 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: MAIN_COMBAT)
.
.
.
INFO:root:2017-07-20 12:28:54 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: FINAL_WRAPUP)
INFO:root:2017-07-20 12:28:54 {TagChangeEntityObserver} [DetectTurns] (entity: GameEntity value: FINAL_GAMEOVER)
```

#### BEGIN_MULLIGAN

- First of the game. (select first draw cards)

#### MAIN_ACTION

- Observing enemy play actions.

#### MAIN_READY

- Observing field cards status.

#### MAIN_START

- Select(Draw) my card from deck.

#### MAIN_CLEANUP

- End of spell card

#### FINAL_GAMEOVER

- End of game.