### DESCRIÇÃO
Efetuar o Agendamento de Avaliações.

### Atores.
1. Professor.

### PRÉ-CONDIÇÕES

Nº | Descrição de Pré Condições
--------- | ------
1 | [Cadastrar Disciplina](Cadastrar-Disciplina)
2 | [Cadastrar Turma](Cadastrar-Turma)

### Fluxo Principal

Nº | Descrição de Fluxo Principal
--------- | ------
1 | Usuário Acessa a Tela de Agendamento das Avaliações. 
2 | Sistema Exibe a Listagem Avaliações.
3 | Usuário Seleciona "Disciplina e Turma".
4 | Sistema Exibe Listagem de Dia/Horários Disponíveis para Avaliação.
5 | Usuário Seleciona "Agendar Data".
6 | Usuário Preenche Campo de Agendamento das Avaliações.
7 | Sistema Validar RN1 - Válida Dia/Horário Solicitado para Agendamento.
8 | Sistema Validar RN2 - Válida Preenchimento dos Campos Obrigatórios.
9 | Usuário Seleciona Opção "Finalizar".
10 | Sistema Atualiza Listagem de Agendamento.

### FLUXO ALTERNATIVO
**Alternativa ao passo 7** - **Validação da RN1**

Nº | Descrição de Fluxo Alternativo
--------- | ------
1 | Usuário Escolhe Dia/Horário que não tem Avaliação.
2 | Sistema Exibe Mensagem "Dia/Horário não Constam Avaliações Marcadas".
3 | Sistema não Autoriza o Agendamento da Avaliação.

**Alternativa ao passo 8** - **Validação da RN2**

Nº | Descrição de Fluxo Alternativo
--------- | ------
1 | Usuário não Preencheu os Campos Obrigatórios.
2 | Sistema Exibe Mensagem "Preencha os Campos Obrigatórios (*)"
3 | Sistema não Aprova o Agendamento da Avaliação.

### ESTRUTURA DE DADOS
**Agendar Avaliações**

Nº | Descrição de Estrutura de Dados
--------- | ------
1 | Aluno.
2 | Disciplina.
3 | Turma.
4 | Assunto da Avaliação.
5 | Data.

### Regras de Negócio

Nº | Descrição de Regra de Negócio
--------- | ------
1 | RN1 Válida Dia e Horário Solicitado para Agendamento.
2 | RN2 Válida Preenchimento dos Campos Obrigatórios.
