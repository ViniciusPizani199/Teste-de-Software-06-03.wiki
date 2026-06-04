<html><body>
<!--StartFragment--><h1 data-section-id="1oujh29" data-start="1838" data-end="1857">Controle de Risco</h1>
<h2 data-section-id="p2xhbx" data-start="1859" data-end="1880">Ação de Controle 1</h2>
<h3 data-section-id="1f0dhsb" data-start="1882" data-end="1913">Referência ao modo de falha</h3>
<p data-start="1915" data-end="1964"><strong data-start="1915" data-end="1964">MF-01 – Redirecionamento incorreto após login</strong></p>
<h3 data-section-id="so9qdk" data-start="1966" data-end="1996">Descrição sucinta do teste</h3>
<p data-start="1998" data-end="2126">Executar testes de navegação para verificar se cada perfil é direcionado para a página correta após o clique no botão de acesso.</p>
<h3 data-section-id="16vli61" data-start="2128" data-end="2146">Casos de teste</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Perfil Selecionado | Resultado Esperado
-- | --
Aluno | aluno.html
Professor | professor.html
Coordenação | coordenacao.html

</div></div>
<h3 data-section-id="ndus8u" data-start="2324" data-end="2346">Resultado esperado</h3>
<p data-start="2348" data-end="2482">Todos os perfis devem acessar exclusivamente sua respectiva área do sistema sem apresentar erros de navegação ou páginas inexistentes.</p>
<hr data-start="2484" data-end="2487">
<h2 data-section-id="p2xhby" data-start="2489" data-end="2510">Ação de Controle 2</h2>
<h3 data-section-id="1f0dhsb" data-start="2512" data-end="2543">Referência ao modo de falha</h3>
<p data-start="2545" data-end="2594"><strong data-start="2545" data-end="2594">MF-01 – Redirecionamento incorreto após login</strong></p>
<h3 data-section-id="so9qdk" data-start="2596" data-end="2626">Descrição sucinta do teste</h3>
<p data-start="2628" data-end="2764">Validar manualmente todos os links existentes nas páginas do sistema para garantir que os arquivos HTML referenciados realmente existam.</p>
<h3 data-section-id="ndus8u" data-start="2766" data-end="2788">Resultado esperado</h3>
<p data-start="2790" data-end="2878">Nenhum link deve gerar erro 404 ou direcionar para uma página diferente da especificada.</p>
<hr data-start="2880" data-end="2883">
<h2 data-section-id="p2xhbz" data-start="2885" data-end="2906">Ação de Controle 3</h2>
<h3 data-section-id="1f0dhsb" data-start="2908" data-end="2939">Referência ao modo de falha</h3>
<p data-start="2941" data-end="2990"><strong data-start="2941" data-end="2990">MF-01 – Redirecionamento incorreto após login</strong></p>
<h3 data-section-id="so9qdk" data-start="2992" data-end="3022">Descrição sucinta do teste</h3>
<p data-start="3024" data-end="3162">Executar um teste de regressão após qualquer alteração nos arquivos HTML para confirmar que a navegação continua funcionando corretamente.</p>
<h3 data-section-id="ndus8u" data-start="3164" data-end="3186">Resultado esperado</h3>
<p data-start="3188" data-end="3273">A atualização de uma página não deve comprometer o acesso às demais áreas do sistema.</p><!--EndFragment-->
</body>
</html>
<html><body>
<!--StartFragment--><h1 data-section-id="dze22h" data-start="3280" data-end="3302">Conclusão da Análise</h1>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Item | Valor
-- | --
Modo de Falha | Redirecionamento incorreto após login
Severidade | 8
Ocorrência | 4
Detecção | 3
RPN | 96
Classificação | Risco Médio
Estratégia de Controle | Testes de navegação, validação de links e testes de regressão

</div></div><!--EndFragment-->
</body>
</html>