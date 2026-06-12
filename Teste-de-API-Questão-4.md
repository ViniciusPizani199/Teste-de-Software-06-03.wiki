4. Relatório de Teste

CT01 – Login válido

Resultado esperado:

200 - Login realizado com sucesso

Resultado obtido:

200 - Login realizado com sucesso

Status:

Aprovado

Evidência

{

  "status": "sucesso",

  "mensagem": "Login realizado com sucesso",

  "token": "jwt-token"

}

CT02 – Email não institucional

Resultado esperado:

400 - Email institucional obrigatório

Resultado obtido:

400 - Email institucional obrigatório

Status:

Aprovado

Evidência


{

  "status": "erro",

  "mensagem": "Email institucional obrigatório"

}