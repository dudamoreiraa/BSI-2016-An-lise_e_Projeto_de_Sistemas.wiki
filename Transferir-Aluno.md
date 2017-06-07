## DESCRIÇÃO
Efetuar Transferência do Aluno no Sistema.

### ATORES
1. Secretária.
2. Coordenador.

### PRÉ-CONDIÇÕES
1. [Cadastrar Aluno](Cadastrar-Aluno)
2. [Cadastrar Curso](Cadastrar-Curso)
3. [Cadastrar Turma](Cadastrar-Turma)
4. [Cadastrar Responsável Financeiro](Cadastrar-Responsável-Financeiro)

### FLUXO PRINCIPAL
1. Usuário Acessa a Tela de Transferência.
2. Sistema Exibe a Listagem de Turmas do Ano Letivo Atual. 
3. Usuário Seleciona "Transferência de Turma".
4. Sistema Exibe Listagem dos Alunos na Turma Selecionada.
5. Usuário Seleciona "Pesquisa".
6. Sistema Mostra Alunos Adequados para fazer Parte da Turma. 
7. Usuário Seleciona Aluno(s) a serem Enturmados.
8. Usuário Clica em "Enturmar".
9. Sistema Válida Regra RN1 - Validar número máximo de alunos por Turma.
10. Sistema Válida Regra RN2 - Não Permitir Enturmação de Aluno com Pendência na Biblioteca.
11. Sistema Válida Regra RN3 - Não Permitir Enturmação de Aluno com Pendência Financeira.
12. Sistema Atualiza Listagem de Alunos na Turma.
13. Usuário Seleciona Opção "Finalizar".
14. Sistema Atualiza Listagem de Turmas com Contadores.

### FLUXO ALTERNATIVO
**Alternativa ao passo 9** {Validação RN1}
1. Usuário Seleciona mais Alunos do que Permitido no Cadastro da Turma.
2. Sistema exibe mensagem "Turma Acima do Limite".
3. Sistema não efetua enturmação.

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