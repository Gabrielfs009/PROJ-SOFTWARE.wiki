# Caso de Uso – Gerenciar Produtos 
### Identificador: 
UC001

### Nome: 
Gerenciar Produtos

### Atores: 
Admin

### Sumário: 
Este caso de uso descreve as atividades do administrador ao gerenciar produtos em uma plataforma de e-commerce. Inclui adicionar, editar e remover produtos.

### Complexidade 
Média

### Regras de Negócio: 
1. O administrador deve estar autenticado para gerenciar produtos.
2. O administrador não pode adicionar um produto que já existe.
3. O administrador não pode remover ou editar um produto que não existe.
4. As informações do produto devem ser válidas (por exemplo, preço e quantidade em estoque não podem ser negativos).

### Pré-condições: 
1. O administrador deve estar autenticado no sistema.

### Pós-condição: 
1. As alterações feitas pelo administrador são salvas e refletidas na lista de produtos.

Pontos de Inclusão: N/A

Pontos de Extensão: N/A

## Fluxo Principal:
### Ações do Ator:
1. O Administrador se autentica no sistema.
2. seleciona a opção "Gerenciar Produtos".
3. escolhe adicionar, editar ou remover um produto.
4. Se o Administrador escolher adicionar um produto, ele fornece as informações do produto.
5. Se o Administrador escolher editar um produto, ele seleciona o produto e fornece as novas informações.
6. Se o Administrador escolher remover um produto, ele seleciona o produto a ser removido.
7. O  Administrador decide sair da opção "Gerenciar Produtos".

### Ações do Sistema:
1. Sistema autentica o Administrador.
2. Sistema exibe a lista atual de produtos.
3. Sistema aguarda a escolha do Administrador.
4. Se o Administrador escolher adicionar um produto, o sistema valida as informações e adiciona o produto à lista.
5. Se o Administrador escolher editar um produto, o sistema valida as informações e atualiza o produto na lista.
6. Se o Administrador escolher remover um produto, o sistema remove o produto da lista.
7. Sistema salva as alterações feitas pelo <ATOR> e reflete na lista de produtos.

# Fluxos Alternativos

## Passo 1 - Autenticação
### Fluxo Alternativo – Falha na autenticação
#### Ações do Ator:
1. No Passo 1, o Administrador tenta se autenticar no sistema.

#### Ações do Sistema:
1. No Passo 1, o sistema falha ao autenticar o Administrador.

## Passo 2 - Selecionar a opção "Gerenciar Produtos"
### Fluxo Alternativo – Falha na autenticação
#### Ações do Ator:
2. No Passo 2, o Administrador seleciona a opção "Gerenciar Produtos".

#### Ações do Sistema:
2. No Passo 2, o sistema não permite que o Administrador acesse a lista de produtos devido à falha na autenticação.

## Passo 3 - Escolher uma opção inválida
### Ações do Ator:
3. No Passo 3, o Administrador escolhe uma opção que não é válida.

### Ações do Sistema:
3. No Passo 3, o sistema identifica que a opção escolhida pelo Administrador não é válida.
4. O sistema exibe uma mensagem de erro e solicita que o Administrador escolha uma opção válida.

## Passo 4 - Adicionar um produto que já existe
### Ações do Ator:
4. No Passo 4, o Administrador tenta adicionar um produto que já existe na lista.
5. O Administrador fornece as informações do produto.

### Ações do Sistema:
4. No Passo 4, o sistema identifica que o produto já existe na lista.
5. O sistema exibe uma mensagem de erro e solicita que o Administrador forneça um nome de produto diferente.

## Passo 5 - Editar um produto que não existe
### Ações do Ator:
5. No Passo 5, o Administrador tenta editar um produto que não existe na lista.

### Ações do Sistema:
5. No Passo 5, o sistema identifica que o produto não existe na lista.
6. O sistema exibe uma mensagem de erro e solicita que o Administrador selecione um produto diferente.

## Passo 6 - Remover um produto que não existe
### Ações do Ator:
6. No Passo 6, o Administrador tenta remover um produto que não existe na lista.

### Ações do Sistema:
6. No Passo 6, o sistema identifica que o produto não existe na lista.
7. O sistema exibe uma mensagem de erro e solicita que o Administrador selecione um produto diferente.

## Passo 7 - Sair da opção "Gerenciar Produtos"
### Fluxo Alternativo – Falha na autenticação
#### Ações do Ator:
7. No Passo 7, o Administrador decide sair da opção "Gerenciar Produtos".

#### Ações do Sistema:
7. No Passo 7, o sistema salva as alterações feitas pelo Administrador e reflete na lista de produtos.

#Fluxos de Exceção
## Passo 1 - Autenticação
### Fluxo de Exceção – Falha na autenticação
#### Ações do Ator:
1. No Passo 1, o Administrador tenta se autenticar no sistema.

#### Ações do Sistema:
1. No Passo 1, o sistema falha ao autenticar o Administrador.

## Passo 2 - Selecionar a opção "Gerenciar Produtos"
### Fluxo de Exceção – Falha na autenticação
#### Ações do Ator:
2. No Passo 2, o Administrador seleciona a opção "Gerenciar Produtos" sem estar autenticado.

#### Ações do Sistema:
2. No Passo 2, o sistema identifica que o Administrador não está autenticado.
3. O sistema exibe uma mensagem de erro e solicita que o Administrador se autentique antes de acessar a lista de produtos.

## Passo 3 - Escolher uma opção inválida
### Fluxo de Exceção – Escolha de opção inválida
#### Ações do Ator:
3. No Passo 3, o Administrador escolhe uma opção que não é válida.

#### Ações do Sistema:
3. No Passo 3, o sistema identifica que a opção escolhida pelo Administrador não é válida.
4. O sistema exibe uma mensagem de erro e solicita que o Administrador escolha uma opção válida.

## Passo 4 - Adicionar um produto com informações inválidas
### Fluxo de Exceção – Informações inválidas
#### Ações do Ator:
4. No Passo 4, o Administrador tenta adicionar um produto com informações inválidas (por exemplo, preço negativo).

#### Ações do Sistema:
4. No Passo 4, o sistema identifica que as informações do produto são inválidas.
5. O sistema exibe uma mensagem de erro e solicita que o Administrador forneça informações válidas para o produto.

## Passo 5 - Editar um produto com informações inválidas
### Fluxo de Exceção – Informações inválidas
#### Ações do Ator:
5. No Passo 5, o Administrador tenta editar um produto com informações inválidas (por exemplo, preço negativo).

#### Ações do Sistema:
5. No Passo 5, o sistema identifica que as informações do produto são inválidas.
6. O sistema exibe uma mensagem de erro e solicita que o Administrador forneça informações válidas para o produto.

## Passo 6 - Remover um produto que não existe
### Fluxo de Exceção – Produto inexistente
#### Ações do Ator:
6. No Passo 6, o Administrador tenta remover um produto que não existe na lista.

#### Ações do Sistema:
6. No Passo 6, o sistema identifica que o produto não existe na lista.
7. O sistema exibe uma mensagem de erro e solicita que o Administrador selecione um produto diferente.

## Passo 7 - Sair da opção "Gerenciar Produtos"
### Fluxo de Exceção – Falha na autenticação
#### Ações do Ator:
7. No Passo 7, o Administrador decide sair da opção "Gerenciar Produtos".

#### Ações do Sistema:
7. No Passo 7, o sistema salva as alterações feitas pelo Administrador e reflete na lista de produtos.

# Regras de Negócio Casos de Uso 
Número: RN1
Regra de Negócio: O Administrador deve estar autenticado no sistema para gerenciar produtos.

Número: RN2
Regra de Negócio: O Administrador não pode adicionar um produto que já existe na lista de produtos.

Número: RN3
Regra de Negócio: O Administrador não pode remover ou editar um produto que não existe na lista de produtos.
