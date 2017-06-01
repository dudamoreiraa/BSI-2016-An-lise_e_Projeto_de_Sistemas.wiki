## DESCRIÇÃO
Efetuar Cadastro de Transferência do Aluno no Sistema.

### ATORES
1. Secretária.
2. Coordenador.

### PRÉ-CONDIÇÕES
1. [Cadastrar Aluno](Cadastrar-Aluno)
2. [Cadastrar Curso](Cadastrar-Curso)
3. [Cadastrar Turma](Cadastrar-Turma)
4. [Cadastrar Responsável Financeiro](Cadastrar-Responsável-Financeiro)

### FLUXO PRINCIPAL
1. Usuário Acessa a Tela de Transferência de Aluno.
2. Sistema Exibe a Listagem de Transferência de Alunos. (Código, Transferir/Limite).
3. Usuário Seleciona "Turma".
4. Sistema Exibe Transferência de Aluno Selecionada.
5. Usuário Seleciona "Pesquisa".
6. Usuário Seleciona Pesquisa de Alunos.
7. Usuário Seleciona Aluno(s) a serem Transferidos.
8. Usuário Clica em "Transferir".
9. Sistema Válida Regra RN1 - Validar número máximo de alunos de transferência de aluno.
10. Sistema Válida Regra RN2 - Não permitir Transferência de Aluno com Pendência na Biblioteca.
11. Sistema Válida Regra RN3 - Não permitir transferir de aluno com pendencia Financeira.
12. Sistema atualiza listagem de alunos na Turma.
13. Usuário SELECIONA OPÇÃO "Finalizar".
14. Sistema Atualiza Listagem de Turmas com Contadores.

### FLUXO ALTERNATIVO
**Alternativa ao passo 7**
1. Usuário não preenche nome da turma.
2. Sistema valida RN1.
3. Sistema exibe a mensagem "Nome da turma deve conter 5 caracteres".

### ESTRUTURA DE DADOS
**Transferência**
1. [Aluno](Cadastrar_Aluno)
2. [Turma](Cadastrar_Turma)
3. DATAHORA
4. USUÁRIO

### REGRA DE NEGÓCIO
1. RN1 Validar número máximo de Alunos por Turma.
2. RN2 Não Permitir Transferência de Aluno com Pendências Na Biblioteca.
3. RN3 Não Permitir Transferência de Aluno com Pendência Financeira. 

### PROTÓTIPOS
1. Listagem de Turmas