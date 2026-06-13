9. Modelagem do Primeiro Teste de Interface de Usuário

Tela: Login

Técnica: Particionamento de Equivalência

Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Email inválido | Formato incorreto | Email inválido
P2 | Email não institucional | Gmail, Hotmail etc. | Email institucional obrigatório
P3 | Email institucional válido | Domínio da instituição | Login realizado com sucesso

Casos de Teste

CT01 – Email inválido

Campo | Valor
-- | --
Email | alunoinstituicao.com
Senha | Senha@123

Resultado esperado: Email inválido.

CT02 – Email não institucional

Campo | Valor
-- | --
Email | aluno@gmail.com
Senha | Senha@123

Resultado esperado: Email institucional obrigatório.

CT03 – Login válido


Campo | Valor
-- | --
Email | aluno@instituicao.edu.br
Senha | Senha@123

Resultado esperado: Login realizado com sucesso.