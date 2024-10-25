### Diagrama de Classe de Dominio
![Diagrama de Classe de Dominio](https://github.com/user-attachments/assets/6fb903be-63a2-4574-bbae-961bf760b6f5)

### Explicação do Diagrama

* **Cliente:** Representa o usuário que navega, adiciona itens ao carrinho e realiza compras. Possui métodos para registrar, fazer login, e adicionar produtos ao carrinho.
* **Produto:** Representa um produto disponível para compra, com atributos como preço, descrição e estoque.
* **Carrinho:** Cada cliente possui um carrinho que contém múltiplos ItemCarrinho (produtos selecionados para compra).
* **ItemCarrinho:** Representa um produto no carrinho, incluindo a quantidade e um método para calcular o subtotal.
* **Pedido:** Gerado após o cliente confirmar a compra, inclui os itens selecionados e seu status.
* **Pagamento:** Vinculado ao pedido, representa os dados e status do pagamento processado.
* **Endereco:** Contém informações de endereço do cliente para entrega.
* **Administrador:** Responsável por gerenciar o estoque de produtos e monitorar e confirmar o envio de pedidos.







