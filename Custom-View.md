you can set a custom view on the selected controller by using `Render::class` on the selected method that will return the class

## Usage

to return an inertia view, please put the vue files inside path `Modules/Your_Module/Resources/views` and after that use, the file name like `Index` on the `Render::class` to return the view with selected data on the `->data()` method like

```php 
public function index()
{
    return Render::make('Index')->module('Roles')->data([])->render();
}
```

the custom view can be extended to the `resources/js/Pages/Resource.vue`
