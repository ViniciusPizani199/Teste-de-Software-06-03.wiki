 Requisitos Funcionais

Os requisitos funcionais descrevem as funcionalidades que o sistema **Smart Planner** deve possuir para auxiliar os usuários na organização de seus compromissos institucionais.

---

 RF1 – Login de usuário

**Classificação:** Funcional

**Descrição:**
O sistema deve permitir que o usuário realize login utilizando e-mail institucional e senha válidos.

**Referência:**
História de Usuário: USUA.1
Regras de Negócio: Acesso permitido apenas mediante login com e-mail institucional e senha.

**Critério de Aceitação (Gherkin):**

Cenário: Login no sistema
Dado que o usuário esteja na tela de login
Quando ele informar um e-mail institucional e senha válidos
Então o sistema deve permitir o acesso ao sistema

---

 RF2 – Cadastro de compromissos

**Classificação:** Funcional

**Descrição:**
O sistema deve permitir que o usuário cadastre compromissos informando título, data e horário.

**Referência:**
História de Usuário: USUA.2
Regras de Negócio: Todo compromisso deve possuir título, data e horário.

**Critério de Aceitação (Gherkin):**

Cenário: Cadastro de compromisso
Dado que o usuário esteja logado no sistema
Quando ele preencher título, data e horário
E clicar em salvar
Então o sistema deve registrar o compromisso no calendário

---

 RF3 – Visualização de compromissos no calendário

**Classificação:** Funcional

**Descrição:**
O sistema deve exibir os compromissos cadastrados em um calendário digital organizado por data.

**Referência:**
História de Usuário: USUA.3
Regras de Negócio: O usuário terá acesso a um calendário digital para visualização dos compromissos.

**Critério de Aceitação (Gherkin):**

Cenário: Visualização do calendário
Dado que existam compromissos cadastrados
Quando o usuário acessar o calendário
Então o sistema deve exibir os compromissos organizados por data

---

 RF4 – Envio de notificações

**Classificação:** Funcional

**Descrição:**
O sistema deve enviar notificações ao usuário antes do horário de um compromisso agendado.

**Referência:**
História de Usuário: USUA.4
Regras de Negócio: O sistema deve enviar notificações antes do horário do compromisso.

**Critério de Aceitação (Gherkin):**

Cenário: Notificação de compromisso
Dado que exista um compromisso agendado
Quando estiver próximo do horário do evento
Então o sistema deve enviar uma notificação ao usuário

---

 RF5 – Edição de compromissos

**Classificação:** Funcional

**Descrição:**
O sistema deve permitir que o usuário edite compromissos criados por ele.

**Referência:**
História de Usuário: USUA.5
Regras de Negócio: O usuário pode modificar apenas compromissos criados por ele.

**Critério de Aceitação (Gherkin):**

Cenário: Editar compromisso
Dado que o usuário esteja logado
Quando ele editar um compromisso criado por ele
Então o sistema deve atualizar as informações do compromisso

---

 RF6 – Exclusão de compromissos

**Classificação:** Funcional

**Descrição:**
O sistema deve permitir que o usuário exclua compromissos criados por ele.

**Referência:**
História de Usuário: USUA.6
Regras de Negócio: O usuário pode modificar apenas compromissos criados por ele.

**Critério de Aceitação (Gherkin):**

Cenário: Excluir compromisso
Dado que o usuário esteja logado
Quando ele excluir um compromisso criado por ele
Então o sistema deve remover o compromisso do calendário
