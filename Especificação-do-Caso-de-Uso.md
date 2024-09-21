## **Caso de Uso 1: Realizar Pagamento**

**Ator Principal:** Cliente

**Atores Secundários:** Sistema de Pagamento

**Descrição:** O cliente, após adicionar produtos ao carrinho, deseja finalizar a compra realizando o pagamento.

### Fluxo Principal:

* O cliente seleciona a opção de finalizar compra.

* O sistema apresenta as opções de pagamento.

* O cliente escolhe a forma de pagamento (ex: cartão de crédito, boleto).

* O sistema envia as informações de pagamento para o sistema externo de pagamento.

* O sistema de pagamento valida as informações e retorna uma confirmação ao sistema.

* O pedido é processado após a confirmação do pagamento.

* O cliente recebe uma confirmação do pedido com os detalhes da compra.

### Fluxo Alternativo:

**Erro no pagamento:** Se o sistema de pagamento não validar as informações (ex: saldo insuficiente ou erro nos dados), o sistema informa o cliente sobre o erro, permitindo que ele tente novamente ou escolha outro método de pagamento.

## **Caso de Uso 2: Gerenciar Estoque**

**Ator Principal:** Admin (Administrador)

**Descrição:** O administrador da loja precisa gerenciar os níveis de estoque dos produtos disponíveis para venda.

### Fluxo Principal:

* O administrador acessa o painel de gerenciamento do sistema.

* O sistema apresenta uma lista de produtos com suas quantidades em estoque.

* O administrador pode realizar as seguintes ações:

   *  Atualizar a quantidade de um produto.

   * Adicionar um novo produto ao estoque.

   * Remover produtos que não estão mais disponíveis.

* O sistema registra as alterações no banco de dados.

* O administrador recebe uma confirmação das atualizações feitas no estoque.

### Fluxo Alternativo:

**Falha no banco de dados:** Caso haja um problema ao atualizar as informações de estoque (ex: falha de conexão), o sistema notifica o administrador e reverte as alterações, solicitando que tente novamente mais tarde.
Esses dois casos de uso ilustram como diferentes atores interagem com o sistema para realizar tarefas comuns em um e-commerce: o cliente finalizando um pedido e o administrador mantendo o sistema atualizado com o estoque.






