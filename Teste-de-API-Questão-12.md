10.Modelagem do Segundo Teste de Interface de Usuário

Tela: Cadastro de Compromisso

Técnica: Análise de Valor de Borda

Regras

O título do compromisso deve possuir:

mínimo de 3 caracteres

máximo de 100 caracteres

CASO DE TESTE


Caso | Entrada | Resultado Esperado
-- | -- | --
CT01 | 2 caracteres | Título inválido
CT02 | 3 caracteres | Compromisso criado
CT03 | 100 caracteres | Compromisso criado
CT04 | 101 caracteres | Título inválido

CT01

Campo | Valor
-- | --
Título | AB
Data | 20/06/2026
Hora | 14:00

Resultado esperado: Título inválido

CT02

Campo | Valor
-- | --
Título | Aula
Data | 20/06/2026
Hora | 14:00

Resultado esperado: Compromisso criado com sucesso.