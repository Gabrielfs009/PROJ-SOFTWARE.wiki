 ## Diagrama

![fLVDRjim3BxxAOYU6-m-84E3e0K6TCMG0hkhCfDgiALKaerXhxF3i4EFUuAysAWVop-D3QNhgR79ZnJ5xoDzOopJjgchWd6hD6mhWT9Y_7MrAMiXXR6QbVIpL72xuggkKNEywcm-IsE5RSJfz-cNWZiXcUGeDBigZWGjk3WoQU7gaM2mPb3Y26HaisLQ2_cidD5MrKVDp0AAiUgbcK8C3Bwo0wlfD6hUv45PiHU](https://github.com/user-attachments/assets/666f5c16-ad8e-47d4-8dd9-e2f9548c54be)

## Detalhes

Este **Diagrama de Sequência** descreve o fluxo de interação entre diferentes atores e sistemas em um processo de compra em um e-commerce, desde o início até a conclusão da compra. Aqui está uma explicação detalhada das etapas:

### Atores e Sistemas Envolvidos:
* **Cliente:** Usuário que está comprando produtos no e-commerce.
* **Administrador do E-commerce:** Responsável por monitorar o status do pedido.
* **Instituição Financeira:** Realiza a verificação do pagamento.
* **Sistema de E-commerce:** Plataforma principal do site de compras.
* **Carrinho de Compras:** Gerencia os produtos adicionados pelo cliente.
* **Sistema de Estoque:** Controla a disponibilidade dos produtos.
* **Sistema de Pagamento:** Processa o pagamento do cliente.
* **Sistema de Notificação:** Envia notificações para o cliente sobre o status da compra.
* **Sistema de Log:** Registra os eventos e ações realizadas durante o processo.

### Etapas do Processo:
1. Navegação e Seleção de Produtos:
   * O Cliente acessa o Sistema de E-commerce, que exibe uma lista de produtos.
   * O Cliente seleciona um produto, e o Sistema de E-commerce adiciona o produto ao Carrinho de Compras. O Carrinho de Compras confirma a adição, e o 
Sistema de E-commerce informa o Cliente.

2. Visualização e Revisão do Carrinho:
   * O Cliente visualiza o resumo do carrinho de compras, que o Carrinho de Compras exibe com informações sobre valores, quantidades e o total.

3. Autenticação para Compra:
   * Se o Cliente não estiver autenticado, ele faz login, e o Sistema de E-commerce verifica suas credenciais no Sistema de Autenticação.
Se o login for bem-sucedido, o Cliente recebe uma confirmação, caso contrário, a sessão é iniciada diretamente se o Cliente já estiver autenticado.

4. Finalização da Compra:

   * O **Cliente** confirma a compra, e o **Sistema de E-commerce** valida a disponibilidade dos produtos com o Sistema de Estoque.
Se os produtos estiverem disponíveis, o Cliente é informado, caso contrário, o Sistema de E-commerce notifica o Cliente sobre a indisponibilidade e possibilita ajustes no carrinho.

5. Processamento do Pagamento:
  * O Sistema de E-commerce solicita informações de pagamento ao Cliente, que as fornece.
  * O Sistema de E-commerce registra a tentativa de pagamento no Sistema de Log e solicita a autorização de pagamento ao Sistema de Pagamento, que comunica com a Instituição Financeira para verificar o pagamento.
  * Se o pagamento for aprovado, o Sistema de E-commerce atualiza o status do pedido, envia uma notificação de pagamento aprovado ao Cliente e reserva os produtos no Sistema de Estoque.
  * Se o pagamento for negado, o Cliente é notificado sobre a falha e orientado a fornecer um novo método de pagamento.

6. Preparação e Envio do Pedido:
  * O Sistema de Estoque confirma que os produtos estão prontos para envio.
  * O Sistema de E-commerce envia a confirmação do envio ao Cliente e conclui a compra com sucesso.

7. Conclusão da Compra:
  * O Sistema de E-commerce envia a confirmação da compra e os detalhes por e-mail ao Cliente e registra o envio dessa confirmação no Sistema de Log.
  * O Administrador do E-commerce monitora o status dos pedidos.

