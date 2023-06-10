Here's the translation of the provided text into English and formatted in Markdown syntax for a GitHub wiki:

`black-List-biome` - a list of biomes where airdrops will not appear. List of all biomes: [Biome API Documentation](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/Biome.html)

`black-List` - a list of blocks on which airdrops will not appear.

`ignored-blocks` - a list of blocks that will be ignored when checking for location evenness.

Let's break down one block of generator settings:

```yaml
settings:
  default:
    world-NORMAL:
      max-y: 85
      offsets:
        x: 0
        y: 1
        z: 0
    world-THE_END:
      max-y: 255
      offsets:
        x: 0
        y: 1
        z: 0
      start-y: 50
    world-NETHER:
      max-y: 255
      check-lava: 25
      start-y: 60
      end-y: 25
      offsets:
        x: 0
        y: 0
        z: 0
```		
`default` - the name of the settings, which can be anything. In the airdrop file, you can specify this name to make the airdrop use these settings (`generator-settings: default`).

`world-NORMAL` - settings for the normal world.

`max-y: 85` - the maximum height at which an airdrop can appear.

`offsets` - the offset of the airdrop. Let's say the generator found a location at 100, 75, 100 with a block at height 75. If you set `y: 1` in 

`offsets`, the airdrop will be placed one block above that location without replacing it. If you set `y: 20`, the airdrop will appear in the air.

`world-THE_END` - similar to above.

For `world-NETHER`, there are additional settings. Let's go through them.

`check-lava: 25` - During location generation in the Nether, the generator randomly generates a location based on X and Y. Then it checks if there is 
lava at height 25. If there is, the generator ignores that location and moves on to the next one. This helps avoid large lava lakes.

`start-y: 60` - If no lava is found at the location, the generator starts looking for a suitable place for the airdrop, starting at height 60 and 
gradually decreasing. If it reaches height `end-y: 25`, it ignores that location.

Now, `check-for-evenness` is the check for location evenness, which helps determine where airdrops can appear. 

```yaml
    check-for-evenness:
      poz:
        start-y: 0
        end-y: 2
        start-x: -2
        end-x: 3
        start-z: -2
        end-z: 3
```
These are simply the coordinates of the blocks that the airdrop will check.

For example, if the airdrop location is 0, 10, 0, the algorithm will work as follows:
`start-x: -2` starts at -2, 10, 0
- Then -1, 10, 0
- 0, 10, 0
- 1, 10, 0
- 2, 10, 0

After that, it moves

along the Z-axis:

- -2, 10, -2
- -1, 10, -2
- And so on.

Once all the blocks are checked along the X and Z axes, it moves up one block according to `start-y: 0` and `end-y: 2`.
If there are any blocks in this area that are not in the `ignored-blocks` list, it is considered as an uneven surface.

Here's a screenshot demonstrating the area where blocks are checked. 
![Screenshot_33](https://github.com/By1337/BAirDrop/assets/115788253/438ed6c9-3770-4e6d-8b9d-86141002977f)

As you can see, even though `end-z: 3` and `end-x: 3` are set to three blocks, it still checks two blocks in the positive X and Z directions from the airdrop.