### POST oauth/token

Método responsável pela geração do token a ser utilizado nas requisições que são necessárias autenticação.
Corpo da requisição:
> {
>     "grant_type": "password",
>     "client_id": 2,
>     "client_secret": "bPpSmjyKo5FY50UcMZac1oTijZMxqyHdcltXuCm4",
>     "username": "comum1@mail.com",
>     "password": "12345"
> }

* As informações de `client_id `e `client_secret` são obtidas durante o processo de instalação, ao executar o comando `php artisan passport:install`;