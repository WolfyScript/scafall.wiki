The PR [scafall#1](https://github.com/WolfyScript/scafall/pull/1) introduces a new wrapper for Data Components across Platforms.
Not all Data Components have a converter implemented on each platform, due to limitations, or simply because they are still WIP.  

The following table lists the current implementation status of the Data Component Converters:

⚫ - Not implemented  
🟢 - Implemented  
🔵 - Partly implemented / WIP / Untested  
🟠 - Implemented with limitations (e.g. loss of information)  
🔴 - Implementation not possible / Requires modding using NMS

| Data Component             | Spigot | Sponge | Notes |
| --------------             | ------ | ------ | ----- |
| attribute_modifiers        | 🔵 | 🔵 | ----- |
| banner_patterns            | 🟢 | 🟢 | ----- |
| base_color                 | 🟢 | 🟢 | ----- |
| bees                       | ⚫ | ⚫ | ----- |
| block_entity_data          | ⚫ | ⚫ | ----- |
| block_state                | ⚫ | ⚫ | ----- |
| bucket_entity_data         | ⚫ | ⚫ | ----- |
| bundle_contents            | 🟢 | ⚫ | ----- |
| can_break                  | 🟠 | 🟠 | Block preconditions are missing |
| can_place_on               | 🟠 | 🟠 | Block preconditions are missing |
| charged_projectiles        | 🟢 | 🟢 | ----- |
| consumable                 | ⚫ | ⚫ | ----- |
| container                  | ⚫ | ⚫ | ----- |
| container_loot             | ⚫ | ⚫ | ----- |
| custom_data                | ⚫ | ⚫ | ----- |
| custom_model_data          | 🟢 | 🟢 | [Changed in upcoming 1.21.4](https://minecraft.wiki/w/Data_component_format#custom_model_data) |
| custom_name                | 🟢 | 🟢 | ----- |
| damage                     | 🟢 | 🟢 | ----- |
| damage_resistant           | ⚫ | ⚫ | ----- |
| debug_stick_state          | ⚫ | ⚫ | ----- |
| death_protection           | ⚫ | ⚫ | ----- |
| dyed_color                 | 🟢 | 🟢 | ----- |
| enchantable                | 🟢 | ⚫ | ----- |
| enchantment_glint_override | 🟢 | 🟢 | ----- |
| enchantments               | 🟢 | 🟢 | ----- |
| entity_data                | ⚫ | ⚫ | ----- |
| equippable                 | ⚫ | ⚫ | ----- |
| firework_explosion         | 🔵 | ⚫ | ----- |
| fireworks                  | 🔵 | ⚫ | ----- |
| food                       | 🟢 | ⚫ | ----- |
| glider                     | ⚫ | ⚫ | ----- |
| hide_additional_tooltip    | ⚫ | ⚫ | ----- |
| hide_tooltip               | ⚫ | ⚫ | ----- |
| instrument                 | 🟢 | 🟢 | ----- |
| intangible_projectile      | 🟢 | 🟢 | ----- |
| item_model                 | 🟢 | ⚫ | ----- |
| item_name                  | 🟢 | ⚫ | ----- |
| jukebox_playable           | ⚫ | ⚫ | ----- |
| lock                       | ⚫ | ⚫ | ----- |
| lodestone_tracker          | ⚫ | ⚫ | ----- |
| lore                       | 🟢 | 🟢 | ----- |
| map_color                  | ⚫ | ⚫ | ----- |
| map_decorations            | ⚫ | ⚫ | ----- |
| map_id                     | 🟢 | ⚫ | ----- |
| max_damage                 | ⚫ | ⚫ | ----- |
| max_stack_size             | ⚫ | ⚫ | ----- |
| note_block_sound           | 🟢 | 🟢 | ----- |
| ominous_bottle_amplifier   | ⚫ | ⚫ | ----- |
| pot_decorations            | 🟢 | 🟢 | ----- |
| potion_contents            | ⚫ | ⚫ | ----- |
| profile                    | 🔵 | 🔵 | ----- |
| rarity                     | ⚫ | ⚫ | ----- |
| recipes                    | 🟢 | 🔴 | Couldn't find API in Sponge to get recipes |
| repairable                 | ⚫ | ⚫ | ----- |
| repair_cost                | 🟢 | 🟢 | ----- |
| stored_enchantments        | 🟢 | 🟢 | ----- |
| suspicious_stew_effects    | ⚫ | ⚫ | ----- |
| tool                       | 🟢 | ⚫ | ----- |
| tooltip_style              | 🟢 | ⚫ | ----- |
| trim                       | ⚫ | ⚫ | ----- |
| unbreakable                | 🟢 | 🟢 | ----- |
| use_cooldown               | ⚫ | ⚫ | ----- |
| use_remainder              | ⚫ | ⚫ | ----- |
| writable_book_content      | ⚫ | ⚫ | ----- |
| written_book_content       | ⚫ | ⚫ | ----- |