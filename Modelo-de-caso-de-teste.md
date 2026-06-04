<html><body>
<!--StartFragment--><h1 data-section-id="1i807z9" data-start="177" data-end="211">1. Partição de Equivalência (PE)</h1>
<h3 data-section-id="1nkcj86" data-start="213" data-end="251">Requisito R1 – Cadastro de Produto</h3>
<p data-start="253" data-end="319"><strong data-start="253" data-end="263">Regra:</strong> O nome do produto deve possuir entre 3 e 50 caracteres.</p>
<h3 data-section-id="lcggir" data-start="321" data-end="348">Classes de Equivalência</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Classe | Descrição | Tipo

CE1 | Nome com menos de 3 caracteres | Inválida

CE2 | Nome entre 3 e 50 caracteres | Válida

CE3 | Nome com mais de 50 caracteres | Inválida

</div></div><!--EndFragment-->
</body>
</html>
<html><body>
<!--StartFragment--><h3 data-section-id="17gv1p5" data-start="568" data-end="586">Casos de Teste</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
ID | Entrada | Classe | Resultado Esperado

PE1 | "AB" | CE1 | Cadastro rejeitado

PE2 | "Notebook" | CE2 | Cadastro realizado

PE3 | Nome com 51 caracteres | CE3 | Cadastro rejeitado

</div></div><!--EndFragment-->
</body>
</html>
<html><body>
<!--StartFragment--><h1 data-section-id="15z3e7" data-start="841" data-end="877">2. Análise de Valor de Borda (BVA)</h1>
<h3 data-section-id="grblp7" data-start="879" data-end="918">Requisito R5 – Geração de Relatório</h3>
<p data-start="920" data-end="978"><strong data-start="920" data-end="930">Regra:</strong> O relatório pode conter entre 1 e 100 produtos.</p>
<h3 data-section-id="1ab8x8t" data-start="980" data-end="1000">Valores de Borda</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Caso | Quantidade de Produtos | Resultado Esperado

BVA1 | 0 | Rejeitar geração

BVA2 | 1 | Aceitar geração

BVA3 | 2 | Aceitar geração

BVA4 | 99 | Aceitar geração

BVA5 | 100 | Aceitar geração

BVA6 | 101 | Rejeitar geração

</div></div><!--EndFragment-->
</body>
</html>
<html><body>
<!--StartFragment--><h1 data-section-id="zmz9c" data-start="1311" data-end="1338">3. Tabela de Decisão (TD)</h1>
<h3 data-section-id="1h663my" data-start="1340" data-end="1376">Requisito R3 – Edição de Produto</h3>
<p data-start="1378" data-end="1423"><strong data-start="1378" data-end="1388">Regra:</strong> A edição só será realizada quando:</p>
<ul data-start="1425" data-end="1486">
<li data-section-id="3bwhty" data-start="1425" data-end="1445">
O produto existir.
</li>
<li data-section-id="1j1y3lf" data-start="1446" data-end="1486">
O usuário possuir permissão de edição.
</li>
</ul>
<h3 data-section-id="1ub8vxp" data-start="1488" data-end="1501">Condições</h3>
<p data-start="1503" data-end="1523">C1 = Produto existe?</p>
<p data-start="1525" data-end="1555">C2 = Usuário possui permissão?</p>
<h3 data-section-id="yndqi4" data-start="1557" data-end="1565">Ação</h3>
<p data-start="1567" data-end="1588">A1 = Permitir edição.</p>
<h3 data-section-id="nk93os" data-start="1590" data-end="1611">Tabela de Decisão</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Condições | Regra 1 | Regra 2 | Regra 3 | Regra 4

Produto existe | S | S | N | N

Possui permissão | S | N | S | N

Permitir edição | X | - | - | -

Bloquear edição | - | X | X | X

</div></div><!--EndFragment-->
</body>
</html>
<html><body>
<!--StartFragment--><h3 data-section-id="17gv1p5" data-start="1875" data-end="1893">Casos de Teste</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
ID | Produto Existe | Permissão | Resultado Esperado

TD1 | Sim | Sim | Edição realizada

TD2 | Sim | Não | Edição bloqueada

TD3 | Não | Sim | Edição bloqueada

TD4 | Não | Não | Edição bloqueada

</div></div><!--EndFragment-->
</body>
</html>
<html><body>
<!--StartFragment--><h1 data-section-id="wpr06e" data-start="2170" data-end="2199">Testes de Controle de Falha</h1>
<h2 data-section-id="1kfamj" data-start="2201" data-end="2239">Partição de Equivalência – Falha F1</h2>
<h3 data-section-id="14w2zfs" data-start="2241" data-end="2274">F1 – Falha ao salvar cadastro</h3>
<p data-start="2276" data-end="2327"><strong data-start="2276" data-end="2286">Regra:</strong> O campo "Nome do Produto" é obrigatório.</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Classe | Entrada | Tipo

CE1 | Campo vazio | Inválida

CE2 | Campo preenchido | Válida

</div></div><!--EndFragment-->
</body>
</html>
<html><body>
<!--StartFragment--><h3 data-section-id="17gv1p5" data-start="2459" data-end="2477">Casos de Teste</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
ID | Entrada | Resultado Esperado

TF-PE1 | Campo vazio | Exibir mensagem de erro

TF-PE2 | Campo preenchido | Cadastro salvo

</div></div><!--EndFragment-->
</body>
</html>
<html><body>
<!--StartFragment--><h2 data-section-id="1ed8wyt" data-start="2660" data-end="2699">Análise de Valor de Borda – Falha F6</h2>
<h3 data-section-id="4lacyy" data-start="2701" data-end="2742">F6 – Lentidão na geração de relatório</h3>
<p data-start="2744" data-end="2806"><strong data-start="2744" data-end="2754">Regra:</strong> O sistema deve gerar o relatório em até 5 segundos.</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Caso | Tempo (s) | Resultado Esperado

TF-BVA1 | 4,9 | Aceitar

TF-BVA2 | 5,0 | Aceitar

TF-BVA3 | 5,1 | Registrar falha

</div></div><!--EndFragment-->
</body>
</html>
<html><body>
<!--StartFragment--><h2 data-section-id="1h7mlxr" data-start="2990" data-end="3021">Tabela de Decisão – Falha F7</h2>
<h3 data-section-id="t9ebhy" data-start="3023" data-end="3068">F7 – Perda de dados após falha do sistema</h3>
<p data-start="3070" data-end="3083"><strong data-start="3070" data-end="3083">Condições</strong></p>
<ul data-start="3085" data-end="3129">
<li data-section-id="1vosad6" data-start="3085" data-end="3104">
Backup realizado?
</li>
<li data-section-id="4jcnyd" data-start="3105" data-end="3129">
Recuperação executada?
</li>
</ul>
<h3 data-section-id="6xsqir" data-start="3131" data-end="3140">Ações</h3>
<ul data-start="3142" data-end="3175">
<li data-section-id="1ljnfjy" data-start="3142" data-end="3160">
Restaurar dados.
</li>
<li data-section-id="g534u9" data-start="3161" data-end="3175">
Exibir erro.
</li>
</ul>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Condições | R1 | R2 | R3 | R4

Backup existe | S | S | N | N

Recuperação executada | S | N | S | N

Restaurar dados | X | - | - | -

Exibir erro | - | X | X | X

</div></div><!--EndFragment-->
</body>
</html>
<html><body>
<!--StartFragment--><h3 data-section-id="17gv1p5" data-start="3391" data-end="3409">Casos de Teste</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
ID | Backup | Recuperação | Resultado Esperado

TF-TD1 | Sim | Sim | Dados restaurados

TF-TD2 | Sim | Não | Erro de recuperação

TF-TD3 | Não | Sim | Erro de recuperação

TF-TD4 | Não | Não | Erro de recuperação

</div></div><!--EndFragment-->
</body>
</html>