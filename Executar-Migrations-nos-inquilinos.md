Quando você cria novas tabelas no banco, seus inquilinos antigos não terão esses dados, mesmo que você execute o comando `php artisan migrate`.

Nesse caso, utilize o comando `php artisan tenants:migrate` para realizar a `migration` para todos os inquilinos.

Veja mais [aqui](https://tenancyforlaravel.com/docs/v3/migrations/#migrations)