### POST /transaction

Método responsável por transferir valores de um usuário para outro.
É necessário informar o token no cabeçalho da requisição.
Somente é possível enviar um valor caso o usuário tenha saldo disponível e seja o mesmo atrelado ao token informado.

Corpo da requisição:
> {
>     "value" : 6.65,
>     "payer" : 1,
>     "payee" : 2
> }

* Somente usuários do tipo 'Comum' podem realizar transferências;
* Caso alguma das etapas do processo de transferência não seja efetuada com sucesso, a transação é desfeita e os valores enviados são devolvidos a conta original;