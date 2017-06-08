## DESCRIÇÃO
Digitalizar Notas de Avaliações dos Alunos. 

### ATORES
2. Coordenador.
3. Professor.

### PRÉ-CONDIÇÕES
1. [Cadastrar Aluno](Cadastrar-Aluno)
2. [Cadastrar Turma](Cadastrar-Turma)
3. [Cadastrar Disciplina](Cadastrar-Disciplina)

### FLUXO PRINCIPAL
1. Usuário Acessa a Tela de Notas Avaliativas de Aluno.
2. Sistema Exibe a Listagem Disciplina.
3. Usuário Seleciona "Disciplina e Turma". 
4. Sistema Abre Campo de "Notas de Avaliações". 
5. Usuário Seleciona "Adiciona Nota". 
6. Sistema Exibe Planilha de Notas. 
7. Sistema Exibe Aluno na Turma Selecionada. 
8. Usuário Preenche os Campos das Notas. 
9. Sistema Válida Regra RN1 - Validar Notas. Usuário seleciona opção "Finalizar"
10. Usuário Seleciona Opção "Finalizar".
11. Sistema Atualiza Listagem de Notas das Avaliações dos Alunos.

Usuário deixa de preencher e/ou excede valor no campo de notas.
Sistema exibe mensagem "Preencha o campo de notas corretamente".
Sistema não atualiza as notas.


### FLUXO ALTERNATIVO
**Alternativa ao passo 9** - **Validação da RN1**
1. Usuário deixa de Preencher e/ou Excede Valor no Campo de Notas.
2. Sistema Exibe Mensagem "Preencha o Campo de Notas Corretamente".
3. Sistema Atualiza as Notas. 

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