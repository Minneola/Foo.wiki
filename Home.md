# **Welcome to the Foo wiki!**
--
Do you have a question? See if it's answered in the [FAQ](https://github.com/Minneola/TestForTransfer/wiki/Frequently-asked-questions)!

## Quick Navigation
| **Setup Guide** | **Technical Documentation** |
| ------------- | ------------- |
| |  |
| [Setup Guide](https://github.com/Minneola/TestForTransfer/wiki) | [The Documentation](https://github.com/Minneola/TestForTransfer/wiki) |
| Test | Foo |


## Smiles
You can define diffrent Smiles. It's possible to call a Controller Action or use Closure function.
```php
// GET
Smile::get('welcome', 'WelcomeController@show'); // calls method show of class WelcomeController
Smile::get('dashboard', 'DashboardController@showBoard'); // calls method showBoard of class DashboardController

// POST
Smile::post('welcome', function()
{
   return 'Request Ok.';
});
```

## Breads
Breads are the Entities of Foo.
```php
<?php

namespace App\Breads;

use Minneola\TestFoo\Bread\OldBreadTrait;
use Minneola\TestFoo\Bread\StaleBread;

class Book extends StaleBread
{
   use OldBreadTrait;

}
```

### OldBreadTrait
When a Bread uses this Trait, they wont be deleted. They'll get an entity flag and can not be found with normal selects.
