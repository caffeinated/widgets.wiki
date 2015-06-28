Now that you have your widget class created, all that is left to do is calling it! This is simple through Blade and Twig (if you're making use of the Caffeinated Sapling Package):

### Blade
```html
{!! Widget::HelloWorld() !!}
```

### Twig
```html
{{ widget_hello_world() }}
```

Passing Parameters
------------------
As mentioned in [Creating Widgets](Creating-Widgets), you may pass any number of additional parameters to your widget instance. Simply pass them through in a key-value array:

### Blade
```html
{!! Widget::HelloWorld(['lorem' => 'ipsum']) !!}
```

### Twig
```html
{{ widget_hello_world({'lorem': 'ipsum'}) }}
```

Every passed parameter is then available within your widget class as `$this->$key`. To the above example would yield `$this->lorem` with a value of `ipsum`.