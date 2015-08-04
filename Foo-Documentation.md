# Getting Started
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
## Files
## Akinates