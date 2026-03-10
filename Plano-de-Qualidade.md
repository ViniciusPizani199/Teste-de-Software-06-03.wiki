Índice pretendido para atributos de qualidade
-
1. Usabilidade

Justificativa:

O sistema será utilizado por usuários que precisam realizar tarefas de forma rápida e intuitiva, portanto a interface deve ser simples e fácil de aprender.

Meta quantitativa:

- Usuário deve conseguir realizar as principais tarefas em até 3 cliques

- Taxa de sucesso em testes de uso ≥ 90%

- Tempo médio de aprendizado inicial ≤ 10 minutos

2. Confiabilidade 

Justificativa:

O sistema precisa funcionar corretamente e evitar falhas durante sua utilização.

Meta Quantitativa:

- Taxa de falhas inferior a 2% durante execução

- Recuperação de erro em menos de 5 segundos

- Disponibilidade mínima de 95% do tempo de execução

3. Desempenho 

Justificativa:

O sistema deve responder rapidamente às ações do usuário.

Meta Quantitativa:

- Tempo de resposta médio ≤ 2 segundos

- Tempo máximo de carregamento de telas ≤ 3 segundos

- Consumo de memória ≤ 200 MB

4. Facilidade de manutenção 

Justificativa:

O software poderá ser expandido ou modificado ao longo do tempo, sendo importante manter código organizado e fácil de alterar.

Meta Quantitativa:

- Cobertura de testes ≥ 70%

- Complexidade ciclomática média ≤ 10

- Tempo médio para correção de defeito ≤ 1 dia

5. Segurança 

Justificativa:

O sistema deve garantir a proteção de dados e evitar acesso indevido.

Meta Quantitativa:

- 100% das funcionalidades críticas protegidas por autenticação

- Nenhuma vulnerabilidade crítica em análise estática de segurança

- Validação de entrada de dados em todas as operações do sistema

Metodologia para Validação do Índice Obtido
-

1. Métricas Utilizadas

Para validar os atributos de qualidade serão utilizadas as seguintes métricas:

Atributo + Métrica = Descrição

- Usabilidade + Taxa de sucesso = Percentual de usuários que completam uma tarefa sem ajuda

- Confiabilidade + Taxa de falhas = Número de falhas por execução

- Desempenho + Tempo de resposta = Tempo entre solicitação e resposta do sistema

- Facilidade de manutenção + Complexidade do código = Medida da complexidade do código

- Segurança + Vulnerabilidade detectadas = Quantidade de falhas encontradas em análise de segurança

2. Ferramentas e Procedimentos de Medição

Testes de Usabilidade

- Testes com usuários simulados

- Observação do tempo necessário para executar tarefas

Análise de Código

- SonarQube

- Linters da linguagem utilizada

- Revisão de código (Code Review)

Testes de Desempenho

Procedimentos:

- Execução repetida de operações críticas

- Medição do tempo de resposta do sistema

Ferramentas possíveis:

- JMeter

- Ferramentas de profiling da linguagem

Testes de Confiabilidade

- Execução de testes automatizados

- Testes de estresse e repetição de operações