# Setting up events is the main part of working with an airdrop.

List of all events

  | Event              | Player        | Description                                                      |
  |--------------------|---------------|------------------------------------------------------------------|
  | `CLICK_CLOSE`        | Yes           | When someone clicks on a closed airdrop                          |
  | `CLICK_OPEN`         | Yes           | When someone clicks on an open airdrop                           |
  | `TIMER`              | No            | An airdrop is called every second                                |
  | `START_EVENT`        | No            | When an airdrop spawns                                           |
  | `END_EVENT`          | No            | When the airdrop ends                                            |
  | `UNLOCK_EVENT`       | No            | When the airdrop opens                                           |
  | `FIRST_OPEN`         | Yes           | When someone opens the airdrop for the first time                |
  | `SUMMONER`           | Yes           | When someone summons the airdrop                                 |
  | `ACTIVATE`           | Yes           | When someone activates the airdrop                               |
  | `STOP_WHEN_EMPTY`    | No            | When the airdrop ends due to depletion (also triggers END_EVENT) |
  | `NONE`               | No/Yes        | This event is not triggered and the listeners are not displayed  |
  | `CRAFT_ITEM`         | Yes           | When someone crafts an item                                      |
  | `UNLOAD`             | No            | When the airdrop is unloaded                                     |
  | `LOAD`               | No            | When the airdrop is loaded                                       |

Usage
```yaml
name:
  description: '&fDescription'
  event: 'TIMER'
  commands:
    - '[MESSAGE_ALL] test!'
```


- "name" can be any value.
- description - should be filled in briefly and clearly, as it will be displayed in the events menu.
- event - specifies the event, and commands are listed in the "commands" section.

This is how it appears in the game.

![Screenshot_30](https://github.com/By1337/BAirDrop/assets/115788253/56c5a601-9f8d-48d2-b836-ee1bb4218f69)

You can also add conditions.
```yaml
requirement:
  check-1:
    type: 'NUMERICAL_CHECK'
    input: '{time-to-start} == 30'
```

| Type           | Description              |
|----------------|--------------------------|
| NUMERICAL_CHECK | Number comparison        |
| STRING_CHECK   | String comparison        |

**NUMERICAL_CHECK:**
- `==` if numbers are equal
- `!=` if numbers are not equal
- `>` if the first number is greater than the second number
- `<` if the first number is less than the second number
- `>=` if the first number is greater than or equal to the second number
- `<=` if the first number is less than or equal to the second number
- `%` remainder of division (`10 % 10 == 0`)

**STRING_CHECK:**
- `==` if strings are equal
- `!=` if strings are not equal
- `contains` if the string contains a specified substring
- `!contains` if the string does not contain a specified substring

Using checks in listeners
```yaml
  alert-start:
    description: '&fMessage about starting in 30 seconds'
    event: 'TIMER'
    requirement:
      check-1:
        type: 'NUMERICAL_CHECK'
        input: '{time-to-start} == 30'
    commands:
      - '[MESSAGE_ALL] {air-name}&7 will appear in 30 seconds!'
```
The `TIMER` event is triggered every second, and `{time-to-start}` is replaced with the time until the start. When there are 30 seconds left until the start, the condition input: '30 == 30' becomes true, and the command `[MESSAGE_ALL]` is executed, sending a message to everyone on the server.

**Mathematical Calculations**

`[math#100 / 10#]` will be replaced with the result of dividing 100 by 10.

Syntax: `[math#<number> <operator> <number>#]`

Note: Only one math block is allowed per line.

Commands

| Command                  | Player        | Description                                   |
|--------------------------|---------------|------------------------------------------------|
| `[MESSAGE]`                | Yes           | Send a message to the player                                   |
| `[MESSAGE_ALL]`            | No           | Send a message to all players                                   |
| `[TITLE]`                  | Yes           | Send a title to the player (text in the middle of the screen)  |
| `[SUB_TITLE]`              | Yes           | Subtitle                                                       |
| `[TITLE_ALL]`              | No           | Send a title to all players (text in the middle of the screen)  |
| `[ACTIONBAR]`              | Yes           | Send an actionbar message to the player (text above the hotbar)|
| `[ACTIONBAR_ALL]`          | No           | Send an actionbar message to all players                        |
| `[CONSOLE]`                | No           | Execute a command as the console                                |
| `[PLAYER]`                 | Yes           | Execute a command as the player                                |
| `[SOUND]`                  | Yes           | Play a sound to the player                                     |
| `[SOUND_ALL]`              | No           | Play a sound to all players                                     |
| `[EFFECT_START-<NAME>-<generate id>]` | No           | Spawn an effect at the airdrop's location            |
| `[EFFECT_STOP-<id>]`       | No           | Stop the effect                                                 |
| `[EFFECT_STOP_ALL]`        | No           | Stop all effects spawned by the airdrop                         |
| `[SET_MATERIAL_<MATERIAL>]` | No           | Set the material of the airdrop                                |
| `[SCHEMATICS_PASTE-<name>]` | No           | Paste a schematic                                              |
| `[SCHEMATICS_REMOVE]`      | No           | Remove the schematic                                            |
| `[SET_TIME_START-<time>]`  | No           | Set the time until start in seconds                             |
| `[SET_TIME_UNLOCK-<time>]` | No           | Set the time until unlock in seconds                            |
| `[SET_TIME_END-<time>]`    | No           | Set the time until end in seconds                               |
| `[SET_REGION]`             | No           | Set the region                                                  |
| `[SET_HOLO_TIME_TO_START]` | No           | Spawn a hologram where the airdrop appears                      |
| `[CALL-<listener>]`        | No           | Call a listener                                                 |
| `[NEAR-PLAYERS=<radius>]`  | No           | Iterate over all players within a radius                        |
| `[RUN_JS=<jsname.js>]`     | No           | Run a script                                                    |
| `[NEW_BOSSBAR]`            | No           | Create a boss bar                                               |
| `[BOSSBAR]`                | No           | Modify a boss bar                                               |
| `[REMOVE_BOSSBAR]`         | No           | Remove a boss bar                                               |
| `[ERROR]`                  | No           | Output an error to the console                                  |
| `[LOGGER]`                 | No           | Output a log to the console                                     |
| `[SCHEDULER]`              | No           | The listener will execute in a separate thread.                 |
| `[ASYNC]`                  | No           | The listener will execute in a separate asynchronous thread.    |
| `[LATER-<time>]`           | No           | The listener will execute with a delay in ticks.                |

* As you can see, some commands require the player to be involved in the event.
* `[LATER-<time>]` - works only in combination with `[SCHEDULER]` or `[ASYNC]`.
* `[SCHEDULER]`, `[ASYNC]`, `[LATER-<time>]` - are executed before checking conditions and it doesn't matter where these commands are placed, whether at the end or at the beginning of all commands.


Example usage of `[NEAR-PLAYERS=<radius>]`.
```yaml
  sound_all:
    description: '&fdescription'
    event: 'TIMER'       
    requirement:       
      check-1:
        type: 'STRING_CHECK'
        input: '{airdrop-is-open} == false' 
    commands:
      - '[NEAR-PLAYERS=30] {CALL-sound}'     
    
  sound:
    description: '&fdescription'
    event: 'NONE'    
    commands:
      - '[SOUND] UI_BUTTON_CLICK'
```