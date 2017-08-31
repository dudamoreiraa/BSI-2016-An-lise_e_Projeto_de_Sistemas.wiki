## DESCRIÇÃO
Efetuar Transferência do Aluno no Sistema.

### ATORES
1. Secretária.
2. Coordenador.

### PRÉ-CONDIÇÕES

Nº | Descrição de Pré-Condições
--------- | ------
1     | [Cadastrar Aluno](Cadastrar-Aluno)
2   | [Cadastrar Curso](Cadastrar-Curso)
3  | [Cadastrar Turma](Cadastrar-Turma)
4  | [Cadastrar Responsáveis Acadêmicos](Cadastrar-Responsáveis-Acadêmicos)

### FLUXO PRINCIPAL

Nº | Descrição de Fluxo Principal
--------- | ------
1     | Usuário Acessa a Tela de Transferência.
2   | Sistema Exibe a Listagem de Turmas do Ano Letivo Atual. 
3  | Usuário Seleciona "Transferência de Turma".
4 |Sistema Exibe Listagem de Todas as Turma.
5|Usuário Seleciona "Transferência de Aluno".
6|Sistema Mostra Alunos Adequados para ser Transferido. 
7|Usuário Seleciona Turma.
8|Usuário Pressiona em "Transferência". 
9|Sistema Válida Regra RN1 - Não Permitir Transferência de Aluno em Ano Letivo Diferente.
10|Sistema Válida Regra RN2 - Não Permitir Transferência de Aluno com Pendência na Financeira.
11| Sistema Atualiza Listagem de Alunos na Turma.
12|Usuário Seleciona Opção "Finalizar".
13|Sistema Atualiza Listagem de Turmas com Contadores.

### FLUXO ALTERNATIVO
**Alternativa ao passo 9** - **Validação RN1**

Nº | Descrição do Fluxo Alternativo
--------- | ------
1     | Usuário Seleciona Maior Número de Alunos do que Permitido no Cadastro da Turma.
2   | Sistema Exibe Mensagem "Turma esta em uma Posição Elevada do Limite".
3  | Sistema não Realiza Enturmação.

**Alternativa ao Passo 10** - **Validação RN2**

Nº | Descrição do Fluxo Alternativo
--------- | ------
1     | Usuário Seleciona Aluno com Pendência Financeira na Instituição.
2   | Sistema Exibe Mensagem "Aluno esta com Pendência Financeira".
3  | Sistema não Realiza Transferência.

### ESTRUTURA DE DADOS
**Enturmação**

Nº | Descrição de Estrutura de Dados
--------- | ------
1     | Aluno.
2   | Turma.
3  | Ano.

### REGRA DE NEGÓCIO

Nº | Descrição de Regra de Negócio
--------- | ------
1     | RN1 Não Permitir Transferência de Aluno em Ano Letivo Diferente.
2   | RN2 Não Permitir Transferência de Aluno com Pendências na Financeira.