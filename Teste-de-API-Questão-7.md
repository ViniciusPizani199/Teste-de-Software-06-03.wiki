7. Implementação do Teste no Postman.

URL

http://localhost:8080/compromissos

Caso de Sucesso

{

  "titulo": "Prova de Engenharia de Software",

  "descricao": "Avaliação final",

  "data": "2026-06-15",

  "hora": "19:00"

}

Tests:

pm.test("Status code deve ser 201", function () {

    pm.response.to.have.status(201);

});

pm.test("Compromisso criado", function () {

    var json = pm.response.json();

    pm.expect(json.mensagem).to.eql("Compromisso criado");

});

Caso de Falha

{

  "titulo": "AB",

  "descricao": "Teste",

  "data": "2026-06-15",

  "hora": "19:00"

}

Tests:

pm.test("Status code deve ser 400", function () {

    pm.response.to.have.status(400);

});

pm.test("Título inválido", function () {

    var json = pm.response.json();

    pm.expect(json.mensagem).to.eql("Título inválido");

});