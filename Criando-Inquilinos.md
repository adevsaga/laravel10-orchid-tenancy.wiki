Para criar rapidamente alguns inquilinos no seu projeto, pode utilizar o seguinte comando:

```php
$ php artisan tinker
>>> $tenant1 = App\Models\Tenant::create(['id' => 'foo']);
>>> $tenant1->domains()->create(['domain' => 'foo.localhost']);
>>>
>>> $tenant2 = App\Models\Tenant::create(['id' => 'bar']);
>>> $tenant2->domains()->create(['domain' => 'bar.localhost']);
```

Veja mais [aqui](https://tenancyforlaravel.com/docs/v3/quickstart/) na seção `Creating tenants`