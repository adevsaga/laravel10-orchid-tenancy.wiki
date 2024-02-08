Algumas vezes, usar o pacote Dusk para testes automatizados pode ser complicado a primeira utilização

Por exemplo, no caso de estar usando o WSL com o Ubuntu 22.04.3, ao rodar o comando `php artisan dusk` ou o comando `php artisan dusk --browse` nada acontece, e no caso de usar a opção `--broswe` apenas abria o chromium e nada era executado.

Para resolver esse problema, foi necessário remover o chromium-browser e instalar o chrome, fazendo os seguintes passos:

```
sudo snap remove chromium-browser
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install ./google-chrome-stable_current_amd64.deb
```

Referência: https://stackoverflow.com/questions/67164512/laravel-dusk-able-to-open-browser-but-not-control-it