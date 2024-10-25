### Especificação do Cenário – Realizar Compra

| Identificador | UC002                                      |
|---------------|-------------------------------------------|
| Nome          | Realizar Compra                           |
| Atores        | Cliente, Instituição Financeira           |
| Sumário       | O cliente navega pelos produtos, adiciona itens ao carrinho, realiza o pagamento e confirma o pedido. |
| Complexidade  | Alta                                      |
| Regras de Negócio | RN1, RN2, RN3                           |
| Pré-condições | O cliente deve estar logado no sistema e o carrinho não deve estar vazio. |
| Pós-condição  | Pedido confirmado e registrado no sistema; estoque atualizado. |
| Pontos de Inclusão | Navegar Produtos, Adicionar ao Carrinho, Realizar Pagamento |
| Pontos de Extensão | Confirmação de Entrega, Avaliar Compra |

---

### Fluxo Principal

| Ações do Ator                 | Ações do Sistema                                    |
|-------------------------------|-----------------------------------------------------|
| 1. O Cliente navega pelos produtos. | 2. O sistema exibe a lista de produtos disponíveis.       |
| 3. O Cliente seleciona um produto e o adiciona ao carrinho. | 4. O sistema adiciona o produto ao carrinho do cliente. |
| 5. O Cliente verifica o carrinho e confirma os itens. | 6. O sistema exibe o resumo do carrinho e total da compra. |
| 7. O Cliente inicia o processo de pagamento. | 8. O sistema solicita as informações de pagamento. |
| 9. O Cliente fornece os dados de pagamento. | 10. O sistema valida os dados e processa o pagamento. |
| 11. Sistema confirma o pagamento com a Instituição Financeira. | 12. A Instituição Financeira retorna confirmação de pagamento. |
| 13. O sistema registra o pedido como pago e confirmado. | 14. Sistema envia uma confirmação de pedido para o cliente. |
| 15. O Cliente finaliza a compra e aguarda a entrega do pedido. | 16. O sistema atualiza o status do pedido e o estoque. |
| 17. Após a entrega, o Cliente pode avaliar a compra. | 18. O sistema exibe a opção de avaliação. |

---

### Fluxos Alternativos

| Ações do Ator                  | Ações do Sistema                                     |
|--------------------------------|------------------------------------------------------|
| 4. O Cliente remove um produto do carrinho. | 5. O sistema atualiza o carrinho e o total da compra. |
| 6. O Cliente visualiza o carrinho atualizado e decide prosseguir. | 7. O fluxo retorna ao Passo 5 do Fluxo Principal. |

| Ações do Ator                  | Ações do Sistema                                     |
|--------------------------------|------------------------------------------------------|
| 8. Cliente escolhe modificar o endereço de entrega. | 9. O sistema solicita o novo endereço. |
| 10. O Cliente insere um novo endereço de entrega. | 11. O sistema salva o novo endereço e atualiza o pedido. |
| 12. O fluxo retorna ao Passo 9 do Fluxo Principal. | |

---

### Fluxos de Exceção

| Ações do Ator                  | Ações do Sistema                                     |
|--------------------------------|------------------------------------------------------|
| 10. O sistema não consegue processar o pagamento. | 11. O sistema informa o cliente sobre a falha e solicita novo método de pagamento. |
| 12. O Cliente fornece um novo método de pagamento. | 13. O sistema tenta novamente processar o pagamento. |
| 14. O pagamento é processado com sucesso. | 15. O fluxo retorna ao Passo 11 do Fluxo Principal. |


| Ações do Ator                  | Ações do Sistema                                     |
|--------------------------------|------------------------------------------------------|
| 3. O Cliente tenta adicionar um produto ao carrinho. | 4. O sistema verifica a disponibilidade do produto e detecta indisponibilidade. |
| 5. O sistema exibe uma mensagem de erro indicando a indisponibilidade do produto. | 6. O Cliente escolhe outro produto ou encerra a compra. |
| 7. O fluxo é retomado no Passo 3 do Fluxo Principal (se o Cliente escolher outro produto). | |

---

### Regras de Negócio Casos de Uso

| Número | Regra de Negócio                                     |
|--------|------------------------------------------------------|
| RN1    | O pagamento deve ser confirmado pela instituição financeira antes do pedido ser processado. |
| RN2    | O estoque do produto deve ser atualizado após a confirmação do pedido. |
| RN3    | Apenas clientes logados podem realizar uma compra. | 

---
