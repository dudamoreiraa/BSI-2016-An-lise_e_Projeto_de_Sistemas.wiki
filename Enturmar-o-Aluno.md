## DESCRIÇÃO
Efetuar Enturmação de Alunos em Turmas Disponíveis no Sistema.

### ATORES
1. Secretária.
2. Coordenador.

### PRÉ-CONDIÇÕES
1. [Cadastrar Aluno](Cadastrar-Aluno)
2. [Cadastrar Turma](Cadastrar-Turma)
3. [Cadastrar Responsáveis Acadêmicos](Cadastrar-Responsáveis-Acadêmicos)

### FLUXO PRINCIPAL
Seq | Ação
--------- | ------
1    | Usuário Acessa a Tela de Enturmação.
2   | Sistema Exibe a Listagem de Turmas do Ano Letivo Atual.
3  | Usuário Seleciona "Turma".
4  | Sistema Exibe Alunos Enturmados na Turma Selecionada. 
5  | Usuário Seleciona "Pesquisa de Alunos".
6  | Sistema Exibe os Alunos Capacitados a Fazer Parte da Turma.
7  | Usuário seleciona Aluno(s) a Serem Enturmados.
8 |Usuário Clica em "Enturmar".
9|Sistema Válida Regra RN1 - Validar número máximo de alunos da turma.
10|Sistema Válida Regra RN2 - Não permitir Enturmação de Aluno com Pendência na Biblioteca.
11|Sistema Válida Regra RN3 - Não permitir enturmação de aluno com pendencia Financeira.
12|Sistema atualiza listagem de alunos na Turma.
13|Usuário Seleciona Opção "Finalizar".
14|Sistema Atualiza Listagem de Turmas com Contadores.










### FLUXO ALTERNATIVO
**Alternativa ao passo 7**
1. Usuário não preenche nome da turma.
2. Sistema valida RN1.
3. Sistema exibe a mensagem "Nome da turma deve conter 5 caracteres".

### ESTRUTURA DE DADOS
**ENTURMAÇÃO**
1. [Aluno](Cadastrar_Aluno)
2. [Turma](Cadastrar_Turma)
3. DATAHORA
4. USUÁRIO

### REGRA DE NEGÓCIO
1. RN1 Validar número máximo de Alunos por Turma.
2. RN2 Não Permitir Enturmação de Aluno com Pendências Na Biblioteca.
3. RN3 Não Permitir Enturmação de Aluno com Pendência Financeira. 

### PROTÓTIPOS
1. Listagem de Turmas

### FLUXO PRINCIPAL
Seq | Ação
--------- | ------
1    | Usuário Acessa a Tela de Enturmação.
2   | Sistema Exibe a Listagem de Turmas do Ano Letivo Atual.
3  | Usuário Seleciona "Turma".
4  | Sistema Exibe Alunos Enturmados na Turma Selecionada. 
5  | Usuário Seleciona "Pesquisa de Alunos".
6  | Sistema Exibe os Alunos Capacitados a Fazer Parte da Turma.
7  | Usuário seleciona Aluno(s) a Serem Enturmados.
8 |Usuário Clica em "Enturmar".
9|Sistema Válida Regra RN1 - Validar número máximo de alunos da turma.
10|Sistema Válida Regra RN2 - Não permitir Enturmação de Aluno com Pendência na Biblioteca.
11|Sistema Válida Regra RN3 - Não permitir enturmação de aluno com pendencia Financeira.
12|Sistema atualiza listagem de alunos na Turma.
13|Usuário Seleciona Opção "Finalizar".
14|Sistema Atualiza Listagem de Turmas com Contadores.