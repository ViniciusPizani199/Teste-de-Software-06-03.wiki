5. Modelagem do Teste (Análise de Valor de Borda)

Endpoint

POST /compromissos

Campo Testado: Título do Compromisso

Regra:

Mínimo 3 caracteres

Máximo 100 caracteres

Caso | Entrada | Resultado Esperado
-- | -- | --
B1 | 2 caracteres | Erro
B2 | 3 caracteres | Sucesso
B3 | 100 caracteres | Sucesso
B4 | 101 caracteres | Erro

CT01 – Abaixo do mínimo

{

  "titulo": "AB",

  "data": "2026-06-15",

  "hora": "14:00"

}

Resultado esperado:

Título inválido

CT02 – Limite mínimo

{

  "titulo": "Aula",

  "data": "2026-06-15",

  "hora": "14:00"

}

Resultado esperado:

Compromisso criado