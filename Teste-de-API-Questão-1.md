<html><body>
<!--StartFragment--><h1 data-section-id="dvlcru" data-start="192" data-end="227">Teste de API 1 – Login de Usuário</h1>
<h2 data-section-id="pugh5i" data-start="229" data-end="287">1. Modelagem do Teste (Particionamento de Equivalência)</h2>
<h3 data-section-id="13cy291" data-start="289" data-end="301">Endpoint</h3>
<p data-start="302" data-end="315"><code data-start="302" data-end="315">POST /login</code></p>
<h3 data-section-id="ladf8y" data-start="317" data-end="355">Campo Testado: Email Institucional</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Índice | Partição | Descrição | Resultado Esperado

-- | -- | -- | --

P1 | Email inválido | Não possui formato válido | Email inválido

P2 | Email não institucional | Email Gmail, Hotmail etc. | Email institucional obrigatório

P3 | Email institucional válido | Email da instituição | Login realizado

</div></div><!--EndFragment-->
</body>
</html>

Casos de Teste

CT01 – Email inválido

{

  "email": "usuarioinstituicao.com",

  "senha": "Senha@123"

}

Resultado esperado:

Email invalido

CT02 – Email não institucional

{

  "email": "usuario@gmail.com",

  "senha": "Senha@123"

}

Resultado esperado:

Email institucional obrigatório

CT03 – Dados válidos

{

  "email": "usuario@universidade.edu.br",

  "senha": "Senha@123"

}

Resultado esperado:

Login realizado com sucesso