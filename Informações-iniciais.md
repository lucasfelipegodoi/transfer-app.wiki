## Características
Projeto desenvolvido usando [Lumem](https://lumen.laravel.com/) e banco de dados MySQL.
A intenção do projeto é exemplificar o cenário de transação financeira entre duas contas.

## Instruções para execução
Após realizado o `git clone` do projeto, é necessário executar os seguintes comandos na raiz do projeto:

`composer install` 

`php artisan key:generate`

Após geração chave do projeto, é necessário copiar o arquivo _.env.example_ renomeando para _.env_ e incluindo as informações de acesso ao banco de dados . Tendo configurado as credenciais de banco de dados, executar:

`php artisan migrate`

`php artisan passport:install`

`php artisan db:seed` - passo opcional, será criado alguns usuários do tipo "Comum" e "Lojista" para testes do projeto

Para que a aplicação fique disponível, é possível ou configurar um servidor local ou utilizar o comando `php artisan serve`, que irá iniciar o projeto no endereço _http://127.0.0.1:8000_

## Documentação 

## Postman
[Download](https://github.com/lucasfelipegodoi/transfer-app/tree/master/docs)
