## Diagrama
![completo](https://github.com/user-attachments/assets/ac174250-0695-4caf-a33b-c8147d7f4c27)

## Detalhes
Este **Diagrama de sequência** descreve um fluxo de e-commerce **mais completo**, incluindo as interações não só com o cliente, mas também com um administrador e uma instituição financeira. Aqui está uma análise dos passos principais:

### Interações do Cliente

   * **Navegar Produtos:** O Cliente acessa a Aplicação de E-commerce (App) para visualizar os produtos disponíveis.

   * **Exibir lista de produtos:** A Aplicação responde exibindo a lista de produtos para o Cliente explorar.

   * **Adicionar ao Carrinho:** O Cliente escolhe produtos de interesse e os adiciona ao seu carrinho de compras.

   * **Realizar Compra:** Com os produtos no carrinho, o Cliente decide finalizar a compra, iniciando o processo de pagamento.

   * **Solicitar Pagamento:** A Aplicação de E-commerce comunica-se com a Instituição Financeira para processar o pagamento, solicitando a autorização e validação da transação.

   * **Confirmar Pagamento:** Após o processamento, a Instituição Financeira confirma o pagamento à Aplicação, permitindo a continuidade do pedido.

   * **Confirmar Pedido:** A Aplicação notifica o Cliente que o pedido foi realizado com sucesso.

   * **Confirmar Entrega:** Após o envio do produto, a Aplicação avisa o Cliente que a entrega foi confirmada, indicando a conclusão da compra.

   * **Avaliar Compra:** O Cliente pode então avaliar o produto e a experiência de compra, fornecendo feedback na Aplicação de E-commerce.

### Interações do Administrador

   * **Monitorar Pedidos:** O Administrador pode acessar a Aplicação de E-commerce para monitorar os pedidos realizados pelos clientes, verificando seu status e andamento.

   * **Confirmar Envio:** Quando um pedido está pronto para ser enviado, o Administrador confirma o envio na Aplicação, acionando o fluxo de notificação de entrega para o cliente.

   * **Gerenciar Produtos e Estoque:** Além do monitoramento de pedidos, o Administrador também gerencia os produtos e o estoque, incluindo a adição de novos itens, atualização de preços, descrição, e quantidade disponível.

### Interações com a Instituição Financeira

A Instituição Financeira é responsável pelo processamento de pagamentos. Quando o cliente realiza uma compra, a Aplicação de E-commerce envia uma solicitação para a instituição, que processa e confirma o pagamento, permitindo que o pedido seja finalizado.

### Resumo

Este fluxo cobre as principais interações em um sistema de e-commerce, incluindo:
* O ciclo de compra do cliente.
* A confirmação e o monitoramento do pedido pelo administrador.
* A integração com uma instituição financeira para pagamento.