our framework has a class for table use to set filters for the table and add a row based actions


## Filters

to add a new filter to the table you need to use some methods on the `table()` method to add

```php
public function table(): Table
{
    return Table::make('table')->filters([
        Filter::make('customer_group_id')->rows([
            HasOne::make('customer_group_id')->relation('customersGroup')->validation("required|array")->label(__('Customer Group'))->model(\Modules\Customers\Entities\CustomersGroup::class),
        ])
    ]);
}
```

## Actions

to add a new action on the row you need to use `->actions()` method on the `Table::class` method like

```php 
public function table(){
    return Table::make('table')->actions([
        Action::make('password')->type('main')->label(__('Password'))->icon('bx bx-lock')->modal('password'),
    ]);
}
```