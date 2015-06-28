Now that we've registered at least one namespace where our widgets may be found, we can go ahead and create our widgets. As an example, let's create a simple "Hello World" widget. The class will be provided below, and then we'll go over it in more detail afterwards to get you off creating your own widgets.

Hello World Widget
------------------
```php
<?php
namespace App\Widgets;

use Caffeinated\Widgets\Widget;

class HelloWorld extends Widget
{
    /**
     * Handle the widget
     *
     * @return mixed
     */
    public function handle()
    {
        dd('Hello World!');
    }
}
```

As you can see, widgets can be set up with minimal code. First off, we created our widget class within the namespace we registered earlier, `App\Widgets`. Secondly, all widget instances must extend the `Caffeinated\Widgets\Widget` abstract class. And finally, the only required method you must define is `handle()`. This is the method that is fired off when a widget is called for within your application.

Resolve Additional Instances From The IOC
-----------------------------------------
You may of course, also use Laravel's IOC to load in any additional class instances you may need through the constructor (such as a repository or model instance). The process is the same as any other class instance within a Laravel application.

```php
...

/**
 * @var \App\Repositories\Example
 */
protected $repository;

/**
 * Constructor method.
 * 
 * @param  \App\Repositories\Example  $example
 */
public function __construct(\App\Repositories\Example $example)
{
    $this->example = $example;
}

...
```

Using Parameters
----------------
Widget's can be optionally passed any number of parameters that you may use within your widget instance. We'll go into more detail about this in [Calling Widgets](Calling-Widgets#passing-parameters).
