# Alert

we have created a magic class for making a toaster alert using `session()` the class takes the message and the type and handles it on the front end.

## Using

To use the `Alert` class is easy at the end of any method you can clickable


```php
return Alert::make(__('Your Message'))->type('success')->fire();
```

the method has 2 types` success`, and `danger` to handle the response
