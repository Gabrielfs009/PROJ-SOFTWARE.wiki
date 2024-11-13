### Diagrama

![dLRRRjGm47rVQV_1RwGg_G6hMXLjGK8ggBJ0-pJnfaQ-R6qd810VWtX0VU0hziSO9uvpDRtisoPZppapPyxap3emhf9YlNf1jWAiPPOKZ1HQ7lughjUht3yabqONbTFazBHxizcG7-iLmTy9uGKbNBdkhzAIKNBj35TbzsnlMAufsGaDCUwk0kLu0GLxRPs-gzZWbcDICyDtF0TppkrUAtx3HHER7L5oexLWeBf](https://github.com/user-attachments/assets/a83c5184-7c7f-4563-8fe3-166f4aeae6a0)

### Explicação do Diagrama de Classes de Projeto

#### **Classes de Domínio (Modelo de Dados e Regras de Negócio)**

1. **Produto**: Representa o modelo de produto com atributos como `id`, `nome`, `preco`, `quantidadeEstoque` e métodos para verificar a disponibilidade e ajustar a quantidade no estoque.
   - Métodos: `verificarDisponibilidade()`, `ajustarQuantidade()`.

2. **Cliente**: Contém informações sobre o cliente, como `id`, `nome`, `email`, `endereco`, além dos métodos para autenticar e revisar a compra.
   - Métodos: `autenticar()`, `revisarCompra()`, `avaliarCompra()`.

3. **Carrinho**: Responsável por armazenar os produtos adicionados à compra. Tem métodos para adicionar produtos, confirmar, calcular o total e visualizar o resumo da compra.
   - Métodos: `adicionarProduto()`, `confirmarProduto()`, `calcularTotal()`, `visualizarResumo()`.

4. **Estoque**: Gerencia a disponibilidade dos produtos no sistema de estoque, validando a quantidade, ajustando e reservando produtos.
   - Métodos: `validarQuantidade()`, `ajustarQuantidade()`, `reservarProduto()`.

5. **Pagamento**: Representa o sistema de pagamento, processando a transação e registrando tentativas de pagamento.
   - Métodos: `processarPagamento()`, `registrarTentativa()`.

6. **Instituicao**: Representa a instituição financeira que autoriza ou nega os pagamentos.
   - Métodos: `autorizarPagamento()`.

7. **Notificacao**: Envia notificações para o cliente, como confirmação de pagamento e envio de pedido.
   - Métodos: `enviarNotificacao()`.

8. **Log**: Registra eventos importantes do sistema, como falhas ou sucesso de pagamentos.
   - Métodos: `registrarLog()`.

#### **Classes de Controle (Lógica de Controle)**

1. **EcommerceController**: Coordena o fluxo da compra no e-commerce, gerenciando o carrinho, estoque, pagamento, notificações e log. 
   - Métodos: `processarCompra()`, `verificarEstoque()`, `notificarCliente()`, `registrarFalha()`.

2. **AutenticacaoController**: Controla a autenticação do cliente e a manutenção da sessão.
   - Métodos: `autenticarUsuario()`, `manterSessao()`.

#### **Classes de Fronteira (Interface com o Usuário)**

1. **EcommerceView**: A interface de usuário para o cliente, exibindo produtos, resumo da compra e mensagens de erro ou sucesso. Também obtém informações de pagamento.
   - Métodos: `mostrarProdutos()`, `exibirResumoCompra()`, `exibirMensagem()`, `obterDadosPagamento()`, `solicitarAutenticacao()`.

2. **AdminView**: Interface de usuário para o administrador, permitindo monitorar o status dos pedidos.
   - Métodos: `monitorarPedidos()`, `exibirStatusPedido()`.

### Relacionamentos:

- **Cliente** interage com o **EcommerceController**, que gerencia o **Carrinho**, **Estoque**, **Pagamento**, **Notificacao**, **Log** e **AutenticacaoController**.
- **Carrinho** contém **Produto**, e **Estoque** também contém **Produto**.
- **Pagamento** solicita autorização de **Instituicao** para concluir a transação.
- **AutenticacaoController** valida o **Cliente**.
- **EcommerceView** e **AdminView** são as interfaces com o usuário e interagem com o **EcommerceController** para realizar as operações necessárias.

Este diagrama de classes de projeto organiza as entidades em categorias, utilizando estereótipos para separar as responsabilidades de **Fronteira**, **Controller** e **Domínio** no sistema de e-commerce.

