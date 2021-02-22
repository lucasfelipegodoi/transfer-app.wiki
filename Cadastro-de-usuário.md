### POST /user

Rota pública destinada ao cadastro de um usuário na aplicação.
Corpo da requisição:
> { 
      "name": "Usuário lojista",
	"email": "comum@mail.com",
	"password": "12345",
    "document" : "43707813886",
    "users_type_id" : 1
}

* O campo `users_type_id` deve ser preenchido obrigatoriamente com 1 para usuário Comum ou 2 para usuário Lojista;
* O campo `document` deve ser preenchido com um CPF/CNPJ válido;
* Os campos `email `e `document` são únicos na aplicação;