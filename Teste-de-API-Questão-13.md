13.Implementação do Segundo Teste de Interface – Cadastro de Compromisso.

Compromisso.HTML

<!DOCTYPE html>
<html>
<head>
    <title>Teste Cadastro de Compromisso</title>
</head>
<body>
    <h1>Teste Automatizado - Cadastro de Compromisso</h1>
    <button onclick="executarTeste()">Executar Teste</button>

    <script src="compromisso.js"></script>
</body>
</html>

Compromisso.JS

const { Builder, By } = require('selenium-webdriver');

async function executarTeste() {

    let driver = await new Builder()
        .forBrowser('chrome')
        .build();

    try {

        await driver.get('http://localhost:3000/compromissos');

        await driver.findElement(By.id('titulo'))
            .sendKeys('Reunião de Projeto');

        await driver.findElement(By.id('data'))
            .sendKeys('2026-06-20');

        await driver.findElement(By.id('hora'))
            .sendKeys('14:00');

        await driver.findElement(By.id('btnSalvar'))
            .click();

        const mensagem = await driver.findElement(By.id('mensagem'))
            .getText();

        if (mensagem === 'Compromisso criado com sucesso') {
            console.log('Teste aprovado');
        } else {
            console.log('Teste reprovado');
        }

    } finally {
        await driver.quit();
    }
}