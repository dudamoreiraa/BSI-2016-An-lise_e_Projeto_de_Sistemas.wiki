## DESCRIÇÃO
Efetuar Enturmação de Alunos em Turmas Disponíveis no Sistema.

### ATORES
1. Secretária.
2. Coordenador.

### PRÉ-CONDIÇÕES

Nº | Descrição de Pré-Condições
--------- | ------
1     | [Cadastrar Aluno](Cadastrar-Aluno)
2   | [Cadastrar Turma](Cadastrar-Turma)
3  | [Cadastrar Responsáveis Acadêmicos](Cadastrar-Responsáveis-Acadêmicos)

### FLUXO PRINCIPAL

Nº | Descrição do Fluxo Principal
:--------- | ------
1    | Usuário Acessa a Tela de Enturmação.
2   | Sistema Exibe a Listagem de Turmas do Ano Letivo Atual.
3  | Usuário Seleciona "Turma".
4  | Sistema Exibe Alunos Enturmados na Turma Selecionada. 
5  | Usuário Seleciona "Pesquisa de Alunos".
6  | Sistema Exibe os Alunos Adequados para Fazer Parte da Turma.
7  | Usuário seleciona Aluno(s) a Serem Enturmados.
8 |Usuário Clica em "Enturmar".
9|Sistema Válida Regra RN1 - Validar número máximo de alunos da turma.
10|Sistema Válida Regra RN2 - Não permitir Enturmação de Aluno com Pendência na Biblioteca.
11|Sistema Válida Regra RN3 - Não permitir enturmação de aluno com pendencia Financeira.
12|Sistema atualiza listagem de alunos na Turma.
13|Usuário Seleciona Opção "Finalizar".
14|Sistema Atualiza Listagem de Turmas com Contadores.

### Fluxo Alternativo
**Alternativa ao passo 9** - **Validação da RN1**

Nº | Descrição do Fluxo Alternativo
--------- | ------
1     | Usuário Seleciona Maior Número de Alunos do que Permitido no Cadastro da Turma.
2   | Sistema Exibe Mensagem "Turma esta em uma Posição Elevada do Limite".
3  | Sistema não Realiza Enturmação.

**Alternativa ao passo 10** - **Validação da RN2**

Nº | Descrição do Fluxo Alternativo
--------- | ------
1     | Usuário Seleciona Aluno com Pendência Financeira na Biblioteca.
2   | Sistema Exibe Mensagem "Aluno esta com Pendência Financeira na Biblioteca".
3  | Sistema não Realiza Enturmação.

**Alternativa ao passo 11** - **Validação da RN3**

Nº | Descrição do Fluxo Alternativo
--------- | ------
1     | Usuário Seleciona Aluno com Pendência Financeira na Instituição.
2   | Sistema Exibe Mensagem "Aluno esta com Pendência Financeira".
3  | Sistema não Realiza Enturmação.

### ESTRUTURA DE DADOS
**ENTURMAÇÃO**

Nº | Descrição de Estrutura de Dados
--------- | ------
1     | Aluno.
2   | Turma.
3  | Data. 
4  | Hora.
5  | Usuário.

### REGRA DE NEGÓCIO

Nº | Descrição de Regra de Negócio
--------- | ------
1     | RN1 Validar número máximo de Alunos por Turma.
2   | RN2 Não Permitir Enturmação de Aluno com Pendências Na Biblioteca.
3  | RN3 Não Permitir Enturmação de Aluno com Pendência Financeira. 