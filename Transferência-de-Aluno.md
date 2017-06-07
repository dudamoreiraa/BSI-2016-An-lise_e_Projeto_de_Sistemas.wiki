## DESCRIÇÃO
Efetuar Transferência do Aluno no Sistema.

### ATORES
1. Secretária.
2. Coordenador.

### PRÉ-CONDIÇÕES

Nº | Descrição de Pré-Condições
--------- | ------
1     | [Cadastrar Aluno](Cadastrar-Aluno)
2   | [Cadastrar Turma](Cadastrar-Turma)
3  | [Cadastrar Responsáveis Acadêmicos](Cadastrar-Responsáveis-Acadêmicos)
4  |[Cadastrar Responsável Financeiro](Cadastrar-Responsável-Financeiro)


### FLUXO PRINCIPAL

Nº | Descrição de Fluxo Principal
--------- | ------
1     | Usuário Acessa a Tela de Transferência.
2   | Sistema Exibe a Listagem de Turmas do Ano Letivo Atual. 
3  | Usuário Seleciona "Transferência de Turma".
4 |Sistema Exibe Listagem dos Alunos na Turma Selecionada.
5|Usuário Seleciona "Transferência de Aluno".
6|Sistema Mostra Alunos Adequados para fazer Parte da Turma. 
7|Usuário Seleciona Aluno(s) a serem Enturmados.
8|Usuário Clica em "Enturmar".
9|Sistema Válida Regra RN1 - Validar número máximo de alunos por Turma.
10|Sistema Válida Regra RN2 - Não Permitir Enturmação de Aluno com Pendência na Biblioteca.
11| Sistema Válida Regra RN3 - Não Permitir Enturmação de Aluno com Pendência Financeira.
12|Sistema Atualiza Listagem de Alunos na Turma.
13|Usuário Seleciona Opção "Finalizar".
14|Sistema Atualiza Listagem de Turmas com Contadores.

### FLUXO ALTERNATIVO
**Alternativa ao passo 9** {Validação RN1}

Nº | Descrição do Fluxo Alternativo
--------- | ------
1     | Usuário Seleciona Maior Número de Alunos do que Permitido no Cadastro da Turma.
2   | Sistema Exibe Mensagem "Turma esta em uma Posição Elevada do Limite".
3  | Sistema não Realiza Enturmação.

### ESTRUTURA DE DADOS
**Enturmação**

Nº | Descrição de Pré-Condições
--------- | ------
1     | Aluno.
2   | Turma.
3  | Data Hora.
4 | Usuário.

### REGRA DE NEGÓCIO


Nº | Descrição de Regra de Negócio
--------- | ------
1     | RN1 Validar Número Máximo de Alunos por Turma.
2   | RN2 Não Permitir Enturmação de Aluno com Pendências na Biblioteca.
3  | RN3 Não Permitir Enturmação de Aluno com Pendências Financeira. 