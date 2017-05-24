### DESCRIÇÃO
Efetuar Cadastro de Disciplina no Sistema.

### ATORES
1. Secretária.

### PRÉ-CONDIÇÕES
1. Ter Executado [Cadastrar Professor](Cadastrar-Professor).

### FLUXO PRINCIPAL
1. Acessar o link "Cadastrar Disciplina".
2. Sistema mostra consulta de disciplina.
3. Usuário clica no botão "Cadastrar".
4. Sistema abre a tela de cadastro conforme protótipo.
5. Preenche a informação.
6. Usuário clica no botão "Salvar".
7. Sistema Validar RN (Regra de Negócio).
8. Sistema Exibe a Mensagem "Disciplina Salva com Sucesso"

### FLUXO ALTERNATIVO
**Alternativa ao passo 7**
1. Usuário Não Preenche Disciplina.
2. Sistema Válida RN1.
3. Sistema exibe a Mensagem "Disciplina Inexistente".

### ESTRUTURA DE DADOS
**Disciplina**
1. Professor.
2. Nome Disciplina.

### REGRA DE NEGÓCIO
1. Válidar a disciplina.