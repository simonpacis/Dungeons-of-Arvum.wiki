# Introducing: Single-Player Mode! AKA Dungeons of Arvum SP.

To enable it, go to the config.php file and change  
```php
$single_player_mode = false;
```
to
```php
$single_player_mode = true;
```

## Objective
The objective in DoA SP is to kill "Kali the King of Thieves" and pick up the Amulet of Yendor. But! Before you can kill him, you have to spawn him. He automatically spawns when you've killed three legendary monsters.

The best way to find legendary monsters is to find the merchant called "The Bounty Hunter" and buy some "Legendary Locators" from him.

Your game is automatically timed. Timing begins when you type "startgame" and ends when you pick up the Amulet of Yendor from Kali. The console will output the time you've used to complete the game. At any point in time you can type "time" to get your current time.

Good luck!