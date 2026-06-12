6. Documentação da API

Endpoint

POST /compromissos

Descrição


Cadastra um compromisso no calendário do usuário.

Body

{

  "titulo": "string",

  "descricao": "string",

  "data": "YYYY-MM-DD",

  "hora": "HH:mm"

}

Resposta 201

{

  "status": "sucesso",

  "mensagem": "Compromisso criado"

}

Resposta 400

{

  "status": "erro",

  "mensagem": "Título inválido"

}