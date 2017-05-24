### DESCRIÇÃO 
Efetuar cadastro de Disciplina no Sistema.

### ATORES
1. Secretária.

### PRÉ-CONDIÇÕES
1. [Cadastrar Professor](Cadastrar-Professor)

### FLUXO-PRINCIPAL
1. Acessar o Link "Cadastro do Responsável".
2. Usuário Clica na Tecla "Cadastrar".
3. Usuário Abre a tela de Cadastro (Conforme protótipo anexo).
4. Usuário Preenche as Informações.
5. Usuário Clica no Botão "Salvar".
6. Sistema Válida as Regras de Negócio.
7. Sistema Exibe Mensagem "Salva com Sucesso".

### FLUXOS ALTERNATIVOS
Alternativa ao passo 6.
1. Usuário Não Preencheu os Campos Obrigatórios.
2. Valida RN1.
3. Mensagem "Deve preencher os campos obrigatórios".

### ESTRUTURA DE DADOS
**(Responsável)**
1. Nome.
2. Aluno pelo Qual é Responsável.
3. Endereço.
4. Telefone.

### REGRAS-DE-NEGÓCIO
1. R1 - Válida Preenchimento dos Campos Obrigatórios.