## DESCRIÇÃO
Efetuar cadastro de turmas no sistema.

### ATORES
1. Secretaria

### PRÉ-CONDIÇÕES
1. Ter executado [Cadastrar Cursos](Cadastrar-Cursos)
2. Ter executado [Cadastrar Disciplina](Cadastrar-Disciplina)

### FLUXO PRINCIPAL
1. Acessar o link "Cadastrar de Turma".
2. Sistema mostra consulta de turmas.
3. Usuário clica no botão "Cadastrar".
4. Sistema abre a tela de cadastro conforme protótipo.
5. Preenche informações.
6. Usuário clica no botão "Salvar".
7. Sistema Validar RN (Regra de Negocio).
8. Sistema exibe a mensagem "Informações salva com sucesso"

### FLUXO ALTERNATIVO
**Alternativa ao passo 7**
1. Usuário não preenche nome da turma
2. Sistema valida RN1
3. Sistema exibe a mensagem "Nome da turma deve conter 5 caracteres"

### ESTRUTURA DE DADOS
**Turma**
1. Ano Letivo
2. Professor
3. Disciplina
4. Nome Turma
5. Horários

### REGRA DE NEGOCIO
1. Validar nome da turma (Tamanho minimo, NÃO PERMITIR DUPLICADO)