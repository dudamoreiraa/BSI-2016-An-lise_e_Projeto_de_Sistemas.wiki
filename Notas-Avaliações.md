## DESCRIÇÃO
Digitalizar Notas de Avaliações dos Alunos. 

### ATORES
2. Coordenador.
3. Professor.

### PRÉ-CONDIÇÕES

Nº | Descrição de Pré-Condições
--------- | ------
1 | [Cadastrar Aluno](Cadastrar-Aluno)
2 | [Cadastrar Turma](Cadastrar-Turma)
3 | [Cadastrar Disciplina](Cadastrar-Disciplina)

### FLUXO PRINCIPAL

Nº | Descrição de Fluxo Principal
--------- | ------
1 | Usuário Acessa a Tela de Notas Avaliativas de Aluno.
2 | Sistema Exibe a Listagem Disciplina.
3 | Usuário Seleciona "Disciplina e Turma". 
4 | Sistema Abre Campo de "Notas de Avaliações". 
5 | Usuário Seleciona "Adiciona Nota". 
6 | Sistema Exibe Planilha de Notas. 
7 | Sistema Exibe Aluno na Turma Selecionada. 
8 | Usuário Preenche os Campos das Notas. 
9 | Sistema Válida Regra RN1 - Validar Notas. Usuário seleciona opção "Finalizar".
10 | Usuário Seleciona Opção "Finalizar".
11 | Sistema Atualiza Listagem de Notas das Avaliações dos Alunos.

### FLUXO ALTERNATIVO
**Alternativa ao passo 9** - **Validação da RN1**

Nº | Descrição de Fluxo Alternativo
--------- | ------
1 | Usuário deixa de Preencher e/ou Excede Valor no Campo de Notas.
2 | Sistema Exibe Mensagem "Preencha o Campo de Notas Corretamente".
3 | Sistema não Realiza as Notas. 

### ESTRUTURA DE DADOS
**Transferência**

Nº | Descrição de Estrutura de Dados
--------- | ------
1 | Aluno.
2 | Turma.
3 | Disciplina.
4 | Notas.

### REGRA DE NEGÓCIO
1. Validar Notas (Valor Mínimo - 0, Valor Máximo - 10)