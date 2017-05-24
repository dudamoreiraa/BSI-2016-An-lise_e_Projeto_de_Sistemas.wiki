### DESCRIÇÃO
Efetuar Cadastro de Professor no Sistema.

### ATORES
1. Secretária.

### FLUXO PRINCIPAL
1. Acessar o Link "Cadastrar Professor".
2. Sistema abre a Tela de Cadastro Conforme o Protótipo.
3. Preenche Informações nos Campos Solicitados.
4. Usuário Clica no botão "Salvar".
5. Sistema Validar RN (Regra de Negocio).
6. Sistema Exibe a Mensagem "Professor Cadastrado".

### FLUXO ALTERNATIVO
**Alternativa ao passo 5**
1. Usuário não Preenche os Campos de Cadastramento Obrigatório.
2. Sistema valida RN1.
3. Sistema Exibe a Mensagem " Preencha os Campos Obrigatórios (*)".

### ESTRUTURA DE DADOS
**Professor**
1. Nome.
2. Sexo.
3. Idade.
4. RG.
5. CPF.
6. Endereço.
7. Estado Civil.
8. Graduação.
9. Telefones.
10. Celular.
11. Email.
12. Disciplina.
13. Turma.

### REGRA DE NEGÓCIO
1. Válidar o Preenchimento do Campos de Cadastramento (Tamanho Mínimo, Selecionar Opções).