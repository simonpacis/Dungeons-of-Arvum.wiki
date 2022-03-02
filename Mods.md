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

### Redeclaring functions (only available in the "gamemodes" branch for testing atm)
You might run into a need of redeclaring functions so you can change the game to exactly how you see fit. As this cannot be done natively in PHP a certain solution has been developed to redeclaring both functions and methods.

First, we will do functions, then methods.

**1: Create array of redeclared functions**

We need to tell the server what functions have been redeclared/overridden, so add the following array to your mods' bootstrap.php-file:

```php
$overridden_functions = [];
```

**2: Add function name of function you want to redeclare**
  
So, if we want to redeclare the parseRepresentation function from mapfunctions.php, we do the following:

```php
$overridden_functions = ['parseRepresentation'];
```

**3: Create the new function**

Anywhere in any of your mods' php-files you then add the new function, making sure to name it exactly as the function it is replacing, just with "mod_" prepended to the function name. Make sure the arguments are the same as the original function. Like so:

```php
function mod_parseRepresentation($string)
{
    echo "This is an overridden function. The game does not work now. The string passed was: " . $string;
    die();
}
```

And that is it for functions. Almost any functions (except some critical ones in the server.php file) can be overridden in this fashion.

### Redeclaring methods
Redeclaring methods works in almost the exact same way as redeclaring functions, but there's a single additional consideration here. Access to the $this variable of the class the method is in.

**1: Perform step 1 from redeclaring functions.**

**2: Add method name of method you want to redeclare**
Make sure to prepend the class name to the method name, followed by '_'. So, if we want to redeclare the spend method from the Item class in classes/item.php, we do the following:

```php
$overridden_functions = ['Item_spend'];
```

**3: Create the new method**
A thing to mention: The last argument passed to these overridden methods will always be the $this-variable referencing the class the method is in. This carries some limitations with it, such as no access to private variables. There is no plan for a fix for this, except making the variables public instead.

Make sure to name the new method "mod_Classname_functionname" for it to be called correctly.

You cannot call the last argument $this, as that is reserved, so a good convention would be to call it $mthis or $mod_this.

```php
function mod_Item_spend($thisplayer, $uses = 1, $mthis)
{
    echo "Method overriding! We can access this item's minimum price like this: " . $mthis->minprice . ".";
    die();
}
```

And that is it for methods. All methods can be overridden in this fashion.

Good luck writing mods.