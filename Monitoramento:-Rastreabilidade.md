Requisitos

R1 – O usuário deve conseguir cadastrar um produto.

R2 – O sistema deve permitir consultar produtos cadastrados.

R3 – O sistema deve permitir editar informações de um produto.

R4 – O sistema deve permitir excluir produtos.

R5 – O sistema deve gerar relatório de análise de risco.

Modos de Falha

F1 – Falha ao salvar cadastro de produto.

F2 – Dados incorretos exibidos na consulta.

F3 – Erro ao atualizar informações do produto.

F4 – Exclusão indevida de produto.

F5 – Relatório gerado com informações incompletas.

F6 – Lentidão excessiva na geração do relatório.

F7 – Perda de dados após falha do sistema.
<html><body>
<!--StartFragment--><html><head></head><body>
Teste | R1 | R2 | R3 | R4 | R5 | F1 | F2 | F3 | F4 | F5 | F6 | F7

-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --

T1 – Cadastro de Produto | A | - | - | - | - | A | - | - | - | - | - | -

T2 – Consulta de Produto | - | A | - | - | - | - | A | - | - | - | - | -

T3 – Edição de Produto | - | - | A | - | - | - | - | A | - | - | - | -

T4 – Exclusão de Produto | - | - | - | A | - | - | - | - | A | - | - | -

T5 – Geração de Relatório | - | - | - | - | A | - | - | - | - | A | C | -

TF1 – Teste de Falha no Cadastro | - | - | - | - | - | I | - | - | - | - | - | P

TF2 – Teste de Consulta Inválida | - | - | - | - | - | - | I | - | - | - | - | -

TF3 – Teste de Atualização Incorreta | - | - | - | - | - | - | - | I | - | - | - | -

TF4 – Teste de Exclusão Indevida | - | - | - | - | - | - | - | - | R | - | - | -

TF5 – Teste de Relatório Incompleto | - | - | - | - | - | - | - | - | - | C | - | -

TF6 – Teste de Desempenho do Relatório | - | - | - | - | - | - | - | - | - | - | P | -

TF7 – Teste de Recuperação de Dados | - | - | - | - | - | - | - | - | - | - | - | C

</body></html><!--EndFragment-->
</body>
</html>
<html><body>
<!--StartFragment--><html><head></head><body>
Símbolo | Significado

-- | --

P | Pendente

C | Em construção

I | Implementado

A | Aprovado

R | Reprovado

_ | Não se aplica

</body></html><!--EndFragment-->
</body>
</html>