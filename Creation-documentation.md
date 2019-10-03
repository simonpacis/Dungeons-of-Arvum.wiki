# Creation documentation

Want to create some custom items, monsters, shops or characters for Dungeons of Arnum? I'll be working on some documentation for it here. You can always implement something and create a pull request. I'd love to see contributed content! Thanks.

## Items

Items are in theory simple, but items have several subtypes that each warrant their own documentation.

### Weapons

Weaponry is awesome. Weapons are items that are able to inflict damage or apply a different status to mobs and other players. There are ranged weapons and melee weapons. Let's go through the default dagger that everyone spawns with, and I'll explain what every line of code does.

The code to the dagger can be found here: [dagger.php](https://github.com/simonpacis/Dungeons-of-Arvum/blob/master/classes/items/weapons/swords/dagger.php).

1. First we create the actual class that will be our weapon. It has to extend the class *Weapon*. Naming conventions of the class follows camelCase.

```php
class dagger extends Weapon
{
```

2. Then we initiate the variables the weapon will contain. Each variable is explained via a comment. Below all possible variables a weapon can have is listed and explained.
```php	public $name; //In-game name of the weapon.
	public $id; //In-game ID of the weapon. The top ID at the moment can be found in the colors.txt file. Increment it by one. This ID is not vital, but some functions in the game does make use of it.
	public $color; //In-game color of the weapon. This is the color of the radius it makes, the color in the inventory and in the chat box. The color has to match the rarity of the weapon. Rarity color hex codes can be found in colors.txt.
	public $rarity; //This is the rarity of the weapon. The rarities can also be found in colors.txt. The rarity is written in lowercase.
	public $maxuses; //If the weapon has a max amount of uses before it breaks, this will be out. Use case for this variable includes a bow's ammo. Say it has 10 arrows when picked up, it's $maxuses then has to be 10.
	public $curuses; //Set to the same as $maxuses on initiation.
	public $description; //The description of the item. When a player picks up the weapon, this is printed in the chat box, and can always be recalled by hitting the describe button.
        public $attack_speed; //How often the weapon can attack. Set to 0 for no limit. Defined in seconds per attack. So 0.5 means the weapon can attack every half second.
	public $radius_type; //In the future, Dungeons of Arnum will support different types of radii. Like, circle, triangle and other cool stuff. For now, only "cube" is implemented.
	public $radius_var_1; //The width of the radius cube in tiles. So a melee weapon would have 1. A bow might have 5 or 6 or something.
	public $radius_var_2; //The height of the radius cube in tiles. So a melee weapon would have 1. A bow might have 5 or 6 or something.
	public $level; //The level required by the player to use this weapon.
	public $no_sell; //Optional. If set to true the player cannot sell the weapon to a store. It is still droppable though.
```

Next step is the use() function. This is what happens when the player hits the number that the item is in in the inventory. As this is a weapon, by using the weapon we'll create a radius so the player can see who'll be hit by the weapon

```php
public function use($thisplayer) //This function is called when the player hits the corresponding key. $thisplayer contains the player who's using the weapon.
{
	if(parent::can_attack($this, $thisplayer, false)) //Check if we can attack. This checks attack_speed and level requirements.
	{
		parent::create_radius($thisplayer, $this->radius_type, $this->radius_var_1, $this->radius_var_2, $this->color); //If we can attack, create the radius visually, so the player can see who'll be hit.
	}
}
```

Then the function that'll be called when the player hits the corresponding key again.

```php
public function useRadius($thisplayer) //Called when the player hits the corresponding key again.
{
	if(parent::can_attack($this, $thisplayer)) //We check if the player can still use the weapon. The third argument (set_new_time) is now omitted, as it's set to true by default. We do this because we're not just checking whether or not the player can use the weapon, now the player is actually using the weapon.
	{
		parent::damage_in_radius(1, "melee", $thisplayer, $this->radius_type, $this->radius_var_1, $this->radius_var_2); //Deal damage in the weapon's radius. Arguments are listed below.
		parent::unset_radius($thisplayer); //Unset the visual radius.
	}
}
```

Explanation of damage_in_radius function. Implemented in Weapon class, which dagger extends.

```php
damage_in_radius($damage, $damage_type, $thisplayer, $radius_type, $radius_var_1, $radius_var_2) {} //Please note that $damage_type is only used for printing what type of damage the player received in the chat box. Maybe something related to this will be implemented later.
```

And that's it for the dagger! It's now implemented successfully.