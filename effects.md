Customizing Effects
```yaml
  ef=5:
    type: EXPANDING-CIRCLE
    ticks: 36000
    timeUpdate: 4
    radius: 1.5
    end-radius: 7 
    step-radius: 0.3 
    count: 0
    viewDistance: 30
    step: 0.05
    offset-x: 0.5
    offset-y: 0.7
    offset-z: 0.5
    number-of-steps: 6.5
    particle: FLAME
    #only REDSTONE#
    size: 3
    color-rgb-r: 0
    color-rgb-g: 255
    color-rgb-b: 255
```
All particles have a type, and depending on the type, the settings may vary.

![Alt Text](https://media.giphy.com/media/GAfcYScJpu8pQQi6zk/giphy.gif)

By changing `timeUpdate: 4` to `timeUpdate: 1`, `radius: 1.5` to `radius: 0`, and `step-radius` to `0.1`, we get the following effect:

![Alt Text](https://media.giphy.com/media/mIdrjwrtgn1bqBjUbz/giphy.gif)

Afterwards, we can change `particle: FLAME` to `particle: FALLING_OBSIDIAN_TEAR` to achieve the following result:

![Alt Text](https://media.giphy.com/media/OpSwV652iqSK7SCJC3/giphy.gif)

```yaml
  ef=5:
    type: EXPANDING-CIRCLE 
    ticks: 36000
    timeUpdate: 1
    radius: 0 
    end-radius: 7 
    step-radius: 0.1
    count: 0
    viewDistance: 30
    step: 0.05
    offset-x: 0.5
    offset-y: 0.7
    offset-z: 0.5
    number-of-steps: 6.5
    particle: FALLING_OBSIDIAN_TEAR
    #only REDSTONE#
    size: 3
    color-rgb-r: 0
    color-rgb-g: 255
    color-rgb-b: 255
```
This is the final version, and we can trigger it using the command in the event:

`[EFFECT_START-ef=5-ef]`, and stop it with `[EFFECT_STOP-ef]` or `[EFFECT_STOP_ALL]`.

Effects can also be combined. For example, to achieve the following result:

![Alt Text](https://media.giphy.com/media/YJXtHGDNTEgMnnDgXz/giphy.gif)

we need to combine these two effects:

```yaml
  ef=1: 
    type: CIRCLE 
    ticks: 36000 
    timeUpdate: 10 
    radius: 1.5 
    count: 0 
    viewDistance: 30 
    step: 0.05 
    offset-x: 0.5 
    offset-y: 0.3
    offset-z: 0.5
    number-of-steps: 6.5 
    particle: DRAGON_BREATH
    #only REDSTONE# 
    size: 3
    color-rgb-r: 0
    color-rgb-g: 255
    color-rgb-b: 255
    
  ef=1=1: 
    type: CIRCLE 
    ticks: 36000 
    timeUpdate: 20 
    radius: 1.5 
    count: 0 
    viewDistance: 30 
    step: 0.5 
    offset-x: 0.5 
    offset-y: 0.4
    offset-z: 0.5
    number-of-steps: 6.5 
    particle: VILLAGER_HAPPY
    #only REDSTONE# 
    size: 3
    color-rgb-r: 0
    color-rgb-g: 255
    color-rgb-b: 255
```
`[EFFECT_START-ef=1-ef]`
`[EFFECT_START-ef=1=1-ef2]`