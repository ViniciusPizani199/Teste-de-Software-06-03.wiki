10. Implementação do Primeiro Teste de Interface – Login

Loguin.HTML

<!DOCTYPE html>
<html>
<head>
    <title>Teste de Login Smart Planner</title>
</head>
<body>
    <h1>Teste Automatizado - Login</h1>
    <button onclick="executarTeste()">Executar Teste</button>

    <script src="login.js"></script>
</body>
</html>

loguin.JS

const { Builder, By, until } = require('selenium-webdriver');

async function executarTeste() {

    let driver = await new Builder()
        .forBrowser('chrome')
        .build();

    try {

        await driver.get('http://localhost:3000/login');

        await driver.findElement(By.id('email'))
            .sendKeys('aluno@instituicao.edu.br');

        await driver.findElement(By.id('senha'))
            .sendKeys('Senha@123');

        await driver.findElement(By.id('btnLogin'))
            .click();

        const mensagem = await driver.findElement(By.id('mensagem'))
            .getText();

        if (mensagem === 'Login realizado com sucesso') {
            console.log('Teste aprovado');
        } else {
            console.log('Teste reprovado');
        }

    } finally {
        await driver.quit();
    }
}