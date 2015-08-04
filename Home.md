# **Welcome to the Foo wiki!**
--
Do you have a question? See if it's answered in the [FAQ](https://github.com/Minneola/TestForTransfer/wiki/Frequently-asked-questions)!

## Quick Navigation
| **Setup Guide** | **Technical Documentation** |
| ------------- | ------------- |
| |  |
| [Setup Guide](https://github.com/Minneola/TestForTransfer/wiki) | [The Documentation](https://github.com/Minneola/TestForTransfer/wiki) |
| Test | Foo |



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
