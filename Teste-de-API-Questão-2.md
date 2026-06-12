2. Documentação da API

Endpoint

Descrição

Realiza autenticação do usuário utilizando email institucional e senha.

Headers

Content-Type: application/json

Body

{

  "email": "string",

  "senha": "string"

}

Resposta 200

{

  "status": "sucesso",

  "mensagem": "Login realizado com sucesso",

  "token": "jwt-token"

}

Resposta 400

{

  "status": "erro",

  "mensagem": "Email institucional obrigatório"

}