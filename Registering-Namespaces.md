Before you begin creating widget's, you must first register the namespace(s) in which they may be found. This is a simple process, and is best done within a service provider. We do this by passing the base namespace to the `Widget::register()` method. An example service provider is provided below.

Example Service Provider
------------------------
```php
<?php
namespace App\Providers;

use Widget;
use Illuminate\Support\ServiceProvider;

class WidgetServiceProvider extends ServiceProvider
{
    /**
     * Bootstrap widget services.
     *
     * @return void
     */
    public function boot()
    {
        //
    }

    /**
     * Register any widget services.
     *
     * @return void
     */
    public function register()
    {
        Widget::register('App\\Widgets');
    }
}
```

`Widget::register()` tells Caffeinated Widgets to scan through the given namespace for any given widget when it's called from your application. You may register as many locations as you need or desire; the package will scan through them all until it finds a match of the called widget class.