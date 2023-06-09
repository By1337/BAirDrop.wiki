AirDrop Settings

- **air-name**: The name of the airdrop. This is displayed to players and can be accessed using the placeholder `%bairdrop_air_name_<air id>%` or `{air-name}`.
- **inv-name**: The title of the airdrop inventory. This text appears at the top of the inventory.
- **chest-inventory-size**: The size of the airdrop inventory. Valid options are 9, 18, 27, 36, 45, and 54.
- **air-id**: The ID of the airdrop. It is used within the plugin, for example, in the command `/bair menu <air id>` or in placeholders.
- **air-spawn-world**: The world in which the airdrop will spawn. It can be changed in-game.
- **air-spawn-radius-n**: The spawn radius of the airdrop.
- **air-spawn-radius-min**: The minimum spawn radius of the airdrop.
- **air-spawn-radius-max**: The maximum spawn radius of the airdrop.
- **air-radius-protect**: The radius of protection around the airdrop. If set to 15, the plugin will protect the entire area within a 15x15x15 block radius around the airdrop.
- **spawn-chance**: The chance of the airdrop appearing. It is used when summoning the airdrop using a specific item.
- **timeToStart**, **search-before-start**, **openingTime**, **time-stop-event**: Time settings for the airdrop, including the time it takes to start, the time for searching the spawn location before the start, the opening time of the airdrop, and the time after opening when the airdrop will be removed.
- **use-pre-generated-locations**: Whether to use pre-generated locations. Pre-generating a certain number of locations allows the airdrop to use them. The plugin will check the validity of the locations before spawning.
- **flatness-check**: Whether to check the flatness of the location. This setting is recommended to use with "use-pre-generated-locations" as it adds complexity to the search for locations and may cause performance issues, especially in the Nether.
- **use-static-loc**: Whether to use a static location. If the pre-generated locations are exhausted, the airdrop will use a static location that can be pre-arranged and protected in advance.
- **generator-settings**: The name of the generator settings preset. The file "generatorSettings.yml" initially contains default and custom presets. You can create your own presets to find the most beautiful locations, and specify the preset name in "generator-settings" for the airdrop to use.
- **air-holo-to-start**: A hologram showing the time until the start. This hologram is not displayed by default, but you can summon it using the command "[SET_HOLO_TIME_TO_START]". It can be useful to inform players in advance about the airdrop spawn location or when the airdrop is summoned using an item.
- **air-holo**, **air-holo-open**, **air-holo-click-wait**: Holograms displayed when the airdrop is closed, open, or waiting for activation.
- **holo-offsets**: The offsets for holograms, indicating how much the hologram should be shifted relative to the airdrop.
- **start-countdown-after-click**: Whether to start the countdown only after the airdrop is clicked. If enabled, the "openingTime" will start counting down only after the airdrop is clicked. Before that, a hologram "air-holo-click

-wait" will be displayed above the airdrop.
- **time-stop-event-must-go**: Ensures that the airdrop event ends even if "start-countdown-after-click" is enabled and the airdrop is never opened (if not clicked). The countdown will continue regardless of the "openingTime".
- **chest-material-n**, **chest-material-locked**, **chest-material-unlocked**: Materials used for the airdrop chest when it is closed or opened. These can also be changed using the command "[SET_MATERIAL_<material>]" within an event, but it won't affect the "chest-material-unlocked" and "chest-material-locked" settings.
- **min-online-players**: The minimum number of players required on the server for the event to start.
- **signed-events**: A list of signed events that can be edited in-game.
- **inv**: A list of items that can be edited in-game.
- **stop-when-empty**: Stops the airdrop when it is empty and triggers the "STOP_WHEN_EMPTY" event.
- **random-slot**: If set to true, the airdrop will shuffle items.