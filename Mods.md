I'm slowly easing into making it possible to do mods in Dungeons of Arvum. This experience will get better as time goes on, but already now you can basically reimplement the entire game to whatever you want.

## Creating the mod
Simply create a folder in the "mods" folder called whatever you want. Let's call it "lotr" in this example, for a Lord of the Rings-themed mod. Afterwards, go to the "mods.php" file in the root of the project, and add "lotr" to the array "$active_mods", like so:

```php
<?php

$active_mods = ["lotr"];
```

## Writing code
First, you must create a "bootstrap.php" file in the root of your new folder for your mod. Here's an example bootstrap-file, but otherwise you can take a look at "core" which implements the regular core of Dungeons of Arvum.

```php
<?php
include_all(realpath(dirname(__FILE__)), true);
$starting_items = ["sting"];

$limited_items=[
	new balrogWhip(),
];
$generic_items=[
	new sting(),
];
$potion_items = [
	new healthpotion(),
];
$spawnable_mobs =[
	new orc(),
	new urukhai()
];

$limited_mobs = [
	new balrog()
];

$spawnable_characters = [
	new prancingPony()
];

$limited_characters = [
	new tomBombadil()
];
```

These different variables describe how the dungeon will be populated. First, the starting items of players, then the limited items (items that can only be gotten once (for more, create multiple entries in the array of the item), then the generic_items (aka unlimited), potion items (for pick-up on potion tiles), and then the same for mobs and characters.

Any other .php-file in the "lotr" folder will now automatically be included on server boot. You can write as much code as you want. Take a look at the classes defined in the "core" mod for inspiration on how you can write the different types of items.

### Redeclaring functions
You might run into a need of redeclaring functions so you can change the game to exactly how you see fit.

This cannot be handled gracefully in PHP, as redeclaring functions is not officially possible. Instead, we turn to the extension called "runkit". This can easily be installed through PECL. Make sure to install runkit7 [https://github.com/runkit7/runkit7](https://github.com/runkit7/runkit7)!

After installing runkit, here's an example of how the "getItem" function declared in "population.php" is redeclared in a mod:

```php
<?php

function override_getItem(){
	$item = new queronsLongSword();;
	return clone $item;
}

$override_getItem = callableToString("override_getItem");
runkit7_function_redefine('getItem', '$min_rarity = "common", $max_rarity = "legendary", $limited_only = false, $generic_only = false, $loot_chance = 1, $potions_only = false', $override_getItem);
```

I'll go through it line for line.

First, we have the new function that is supposed to override the old function. Let's call it "override_getItem". You do not need to define arguments here, as runkit will take care of this for us later. In this function you write the new code for the getItem function. In this case, we make sure that anything that calls getItem gets a Queron's Longsword back.

Now, we have to convert our new function to a string, so we can pass it on to runkit. We put it in a variable called "override_getItem" by calling the function "callableToString" on our new function "override_getItem".

Then, we turn to runkit, calling the function "runkit7_function_redefine", which we give the following three arguments:

1. Name of function to redefine
2. Argument list for the function
3. Code for new function as a string

And that's all there is to it. Whenever Dungeons of Arvum calls `getItem()`, it calls our new function that we have defined.

Good luck writing mods.