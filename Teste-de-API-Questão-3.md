3. Implementação do Teste no Postman

URL

http://localhost:8080/login

Caso de Sucesso

Body:

{

  "email": "usuario@universidade.edu.br",

  "senha": "Senha@123"

}

Tests:

pm.test("Status code deve ser 200", function () {

    pm.response.to.have.status(200);

});

pm.test("Login realizado", function () {

    var json = pm.response.json();

    pm.expect(json.mensagem).to.eql("Login realizado com sucesso");

});

Caso de Falha

{

  "email": "usuario@gmail.com",

  "senha": "Senha@123"

}

Tests:

pm.test("Status code deve ser 400", function () {

    pm.response.to.have.status(400);

});

pm.test("Email institucional obrigatório", function () {

    var json = pm.response.json();

    pm.expect(json.mensagem).to.eql("Email institucional obrigatório"); 
}); 