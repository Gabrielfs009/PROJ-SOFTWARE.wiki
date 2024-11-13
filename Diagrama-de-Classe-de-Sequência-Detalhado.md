### Diagrama
![hLVBQXin5DqR_0-Nh6kw3xZ460SAQIWsT5Ewa6Tk78KPoP4qG-dVb2vA5rts2_nZlTBeENuaXMQJpFYSe_iuzygvqOOfqxNDTC8g8nKi6ux2O7YyMjGj5rmRnMfwh2MiPfLiMrGLNW7Ju3wVJlQamYk-PyB0rORms3AeSOnUXQSHOycKuk9HMifIjdl5jCE7znSEq4O-Trvz-Fiy-2FRiPRIamuUdqQ4zq8RRZf](https://github.com/user-attachments/assets/26b7802c-6323-4c5d-bfd7-900ea5c5fa26)


### Descrição do Diagrama:

- **Cliente**: Ator que interage com o sistema de e-commerce. Ele seleciona os produtos, realiza login, confirma a compra, fornece informações de pagamento e avalia a compra.
- **Administrador do E-commerce (Admin)**: Ator que monitora os pedidos no sistema.
- **Sistema de E-commerce (Ecommerce)**: Responsável por gerenciar a navegação do cliente, o carrinho de compras, a validação de estoque e a finalização do pedido.
- **Carrinho de Compras (Carrinho)**: Exibe os produtos selecionados, fornece um resumo da compra e atualiza as quantidades.
- **Sistema de Estoque (Estoque)**: Valida a disponibilidade de produtos e ajusta as quantidades no sistema.
- **Sistema de Pagamento (Pagamento)**: Gerencia o processo de pagamento, incluindo o registro de tentativas de pagamento e a solicitação de autorização à instituição financeira.
- **Instituição Financeira (Instituicao)**: Autoriza ou recusa os pagamentos.
- **Sistema de Notificação (Notificacao)**: Envia notificações ao cliente, incluindo confirmação de pagamento e conclusão da compra.
- **Sistema de Log (Log)**: Registra atividades no sistema, como login do cliente e tentativas de pagamento.
- **Sistema de Autenticação (Autenticacao)**: Gerencia o login do cliente e a manutenção da sessão.

### Fluxo de Eventos:

1. O **Cliente** acessa o sistema, navega e adiciona produtos ao carrinho.
2. O **Cliente** faz login (se necessário) e confirma a compra.
3. O **Ecommerce** valida a disponibilidade dos produtos com o **Estoque**.
   - Se o produto não estiver disponível, o **Ecommerce** informa ao cliente e registra a falha.
   - Se o produto estiver disponível, o **Carrinho** é atualizado e o processo de pagamento é iniciado.
4. O **Pagamento** solicita autorização à **Instituição Financeira**.
   - Se o pagamento for aprovado, o **Ecommerce** confirma o pedido, reserva os produtos e envia uma notificação ao cliente.
   - Se o pagamento for recusado, o **Ecommerce** solicita um novo método de pagamento.
5. O **Ecommerce** prepara o envio e envia uma notificação de conclusão da compra.
6. O **Cliente** recebe um pedido de avaliação, envia a avaliação e o **Ecommerce** confirma o recebimento.

Este diagrama representa um fluxo completo de compra em um sistema de e-commerce, incluindo navegação, autenticação, validação de estoque, processamento de pagamento e conclusão da compra.