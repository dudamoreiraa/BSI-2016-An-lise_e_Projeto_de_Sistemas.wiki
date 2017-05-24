### DESCRIÇÃO
Efetuar Cadastro de Aluno no Sistema.

### ATORES
1. Secretária.

### FLUXO PRINCIPAL
1. Acessar o link "Cadastrar Aluno".
2. Sistema Abre a Tela de Cadastro conforme o Protótipo.
3. Preenche Informações nos campos Solicitados.
4. Usuário Clica no Botão "Salvar".
5. Sistema Válidar RN (Regra de Negócio).
6. Sistema exibe a mensagem "Aluno Cadastrado".

### FLUXO ALTERNATIVO
**Alternativa ao passo 5**
1. Usuário não Preenche o Campos de Cadastramento Obrigatório. 
2. Sistema Válida RN1.
3. Sistema Exibe a Mensagem " Preencha os Campos Obrigatórios (*)"

### ESTRUTURA DE DADOS
**Aluno**
1. Nome.
2. Sexo.
3. Idade.
4. RG.
5. CPF.
6. Endereço.
7. Nome do Pai.
8. Nome da Mãe.
9. Telefones para Contato.
10. Email.

### REGRA DE NEGÓCIO
1. Válidar o Preenchimento do campo de Cadastramento (Tamanho Mínimo, selecionar Opções).
