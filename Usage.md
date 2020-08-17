## This page describes usage of versions above 2.0.0

### Requirements:
1. The mod has to be installed properly.
2. Elytra Swap has to be enabled by player. If mod is installed on client, that can be done using a keybind; "p" by default.
   In case that mod is only installed on server, then player can use a command.

### Gameplay:
Whenever there is an elytra in your inventory and you being to fall down, this mod will automatically switch any chestplate that is in elytra's slot with that elytra and back upon landing.

In case when you have more than one elytra or chestplate, you can set which items will first be used for swapping using another command.

Another neat feature provided by this mod is easy takeoff. When you click in the air with a firework in hand while you stand on the ground, have an elytra in the inventory, and there are at least 15 blocks of air above (configurable), you will get kicked up into the air.

### Command:
This mod uses one main command: `/swap` which does not require any permissions. Next, there are two options:
 * `toggle`, which lets you enable and disable mod's functionality with options `enable` and `disable`.
    If don't provide any potions you'll see message telling you whether elytra swap is enabled or not.
 * `apply`, which lets you set which item would be used first for swapping. Let's say that you have two or more elytras or chestplates, but you want only      one, exact elytra to be used.  
  Then you place that elytra into your hot bar and put it in your main hand. Next, using above command `swap   apply [value]`, where value is a number between 0 and 10.  
  If you choose 0, then no priority will be applied and any already applied will be removed.


