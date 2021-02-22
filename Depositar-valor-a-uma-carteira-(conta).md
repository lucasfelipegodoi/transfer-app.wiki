### POST  /deposit

Método responsável por enviar um valor a uma carteira específica.
É necessário informar o token de acesso na requisição.
Somente é possível incluir um valor a carteira do usuário vinculado ao token.

Corpo da requisição
> {
>     "wallet_id": 1,
>     "value": 20
> }

* A informação `wallet_id` é obtida na chamada do método de busca de informações do usuário;