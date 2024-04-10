# Caso de Uso – Gerenciar Produtos 
Identificador: UC001

Nome: Gerenciar Produtos

Atores: Admin

Sumário: Este caso de uso descreve as atividades do administrador ao gerenciar produtos em uma plataforma de e-commerce. Inclui adicionar, editar e remover produtos.

Complexidade: Média

Regras de Negócio: 
1. O administrador deve estar autenticado para gerenciar produtos.
2. O administrador não pode adicionar um produto que já existe.
3. O administrador não pode remover ou editar um produto que não existe.
4. As informações do produto devem ser válidas (por exemplo, preço e quantidade em estoque não podem ser negativos).

Pré-condições: 
1. O administrador deve estar autenticado no sistema.

Pós-condição: 
1. As alterações feitas pelo administrador são salvas e refletidas na lista de produtos.

Pontos de Inclusão: N/A

Pontos de Extensão: N/A

## Fluxo Principal:
Ações do Ator:
1. O <ATOR> (Administrador) se autentica no sistema.
2. O <ATOR> seleciona a opção "Gerenciar Produtos".
3. O <ATOR> escolhe adicionar, editar ou remover um produto.
4. Se o <ATOR> escolher adicionar um produto, ele fornece as informações do produto.
5. Se o <ATOR> escolher editar um produto, ele seleciona o produto e fornece as novas informações.
6. Se o <ATOR> escolher remover um produto, ele seleciona o produto a ser removido.
7. O <ATOR> decide sair da opção "Gerenciar Produtos".

Ações do Sistema:
1. Sistema autentica o <ATOR>.
2. Sistema exibe a lista atual de produtos.
3. Sistema aguarda a escolha do <ATOR>.
4. Se o <ATOR> escolher adicionar um produto, o sistema valida as informações e adiciona o produto à lista.
5. Se o <ATOR> escolher editar um produto, o sistema valida as informações e atualiza o produto na lista.
6. Se o <ATOR> escolher remover um produto, o sistema remove o produto da lista.
7. Sistema salva as alterações feitas pelo <ATOR> e reflete na lista de produtos.
