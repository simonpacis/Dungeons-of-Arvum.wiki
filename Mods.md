I'm slowly easing into making it possible to do mods in Dungeons of Arvum. This experience will get better as time goes on, but already now you can basically reimplement the entire game to whatever you want.

## Creating the mod
Simply create a folder in the "mods" folder called whatever you want. Let's call it "lotr" in this example, for a Lord of the Rings-themed mod. Afterwards, go to the "mods.php" file in the root of the project, and add "lotr" to the array "$active_mods", like so:

```php
<?php

$active_mods = ["lotr"];
```

