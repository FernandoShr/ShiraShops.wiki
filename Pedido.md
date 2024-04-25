## Shopping API - Pedido

---

## Consulta
### Estória
>  **Eu, como** Micro Serviço de Usuário do Sistema de E-commerce IBM,
>
>  **Quero** consultar um pedido e obter todos os dados no sistema IBM Shop.

---

### Cenários

---

### Cenário 1: Consultar todos os pedidos de um usuário (findAll)
#### Role: Admin/User
#### Tipo de Req.: GET
#### Obrigatório: Id do Usuário

### Existem pedidos registrados.
Deve retornar todos os pedidos de um usuário com a lista de ``detalhe_pedido`` atrelada ao pedido.

#### Exemplo de retorno em JSON:
<pre>
<code>

{
    "pedido": [
        {
            "id": 1,
            "dataCriacao": "2023-04-12T17:51:08",
            "dataModificacao": null,
            "statusPedido": 1,
            "totalPedido": 6300.00,
            "detalhePedido": [
                {
                    "id": 1,
                    "Produto": {
                        "nomeProduto": "Celular Motorola",
                        "valorUnitario": 2000.00
                    },
                    "quantidade": 3,
                    "subtotal": 6000.00
                },
                {
                    "id": 2,
                    "Produto": {
                        "nomeProduto": "Mousepad IBM",
                        "valorUnitario": 150.00
                    },
                    "quantidade": 2,
                    "subtotal": 300.00
                }
            ]
        },
        {
            "id": 2,
            "dataCriacao": "2023-04-12T17:51:08",
            "dataModificacao": null,
            "statusPedido": 2,
            "totalPedido": 500.00,
            "detalhePedido": [
                {
                    "id": 1,
                    "Produto": {
                        "nomeProduto": "Caixa Organizadora",
                        "valorUnitario": 150.00
                    },
                    "quantidade": 2,
                    "subtotal": 300.00
                },
                {
                    "id": 2,
                    "Produto": {
                        "nomeProduto": "Fone JBL",
                        "valorUnitario": 200.00
                    },
                    "quantidade": 1,
                    "subtotal": 200.00
                }
            ]
        }

    ]
}

</code>
</pre>

### Não existem pedidos registrados.
Deve retornar uma lista vazia de pedidos.

### O usuário informa um id incorreto, inexistente ou de um usuário inativo.
Deve retornar uma mensagem e um código adequado.
- Mensagem: "Desculpe, não foi possível retornar a lista de pedidos. O usuário informado não existe."
- Código: 404 - Not Found

---

### Cenário 2: Consulta por Id (findById)
#### Role: Admin/User
#### Tipo de Req.: GET
#### Obrigatório: Id do Pedido

### O usuário informa um Id de pedido existente.
Deve retornar um JSON com as informações do pedido e a lista de ``detalhe_pedido`` atrelada ao pedido.
- Código: 200 - OK
- JSON:
<pre>
<code>
{
    "pedido": [
        {
            "id": 1,
            "dataCriacao": "2023-04-12T17:51:08",
            "dataModificacao": null,
            "statusPedido": 1,
            "totalPedido": 6300.00,
            "detalhePedido": [
                {
                    "id": 1,
                    "Produto": {
                        "nomeProduto": "Celular Motorola",
                        "valorUnitario": 2000.00
                    },
                    "quantidade": 3,
                    "subtotal": 6000.00
                },
                {
                    "id": 2,
                    "Produto": {
                        "nomeProduto": "Mousepad IBM",
                        "valorUnitario": 150.00
                    },
                    "quantidade": 2,
                    "subtotal": 300.00
                }
            ]
        }
    ]
}
</code>
</pre>

### O usuário informa um Id incorreto ou inexistente.
Deve retornar uma mensagem e um código adequado.
- Mensagem: "Desculpe, não foi possível encontrar esse pedido."
- Código: 404 - Not Found

---

### Cenário 3: Consulta por Status (findAllByStatus)
#### Role: Admin/User
#### Tipo de Req.: GET
#### Obrigatório: Status do Pedido

### O usuário informa um status válido e recebe uma lista de Pedidos com aquele status.
Deve retornar um código adequado e um JSON com a lista de Pedidos onde, para cada pedido, deve ser informado também os detalhes do pedido.
- Código: 200 - OK
- JSON:
<pre>
<code>

{
    "pedido": [
        {
            "id": 1,
            "dataCriacao": "2023-04-12T17:51:08",
            "dataModificacao": null,
            "statusPedido": 1,
            "totalPedido": 6300.00,
            "detalhePedido": [
                {
                    "id": 1,
                    "Produto": {
                        "nomeProduto": "Celular Motorola",
                        "valorUnitario": 2000.00
                    },
                    "quantidade": 3,
                    "subtotal": 6000.00
                },
                {
                    "id": 2,
                    "Produto": {
                        "nomeProduto": "Mousepad IBM",
                        "valorUnitario": 150.00
                    },
                    "quantidade": 2,
                    "subtotal": 300.00
                }
            ]
        },
        {
            "id": 2,
            "dataCriacao": "2023-04-12T17:51:08",
            "dataModificacao": null,
            "statusPedido": 1,
            "totalPedido": 500.00,
            "detalhePedido": [
                {
                    "id": 1,
                    "Produto": {
                        "nomeProduto": "Caixa Organizadora",
                        "valorUnitario": 150.00
                    },
                    "quantidade": 2,
                    "subtotal": 300.00
                },
                {
                    "id": 2,
                    "Produto": {
                        "nomeProduto": "Fone JBL",
                        "valorUnitario": 200.00
                    },
                    "quantidade": 1,
                    "subtotal": 200.00
                }
            ]
        }

    ]
}

</code>
</pre>

### O usuário informa um status inválido, inexistente ou não informa um status.
Deve retornar uma mensagem e um código adequado.
- Mensagem: "Desculpe, não foi possível encontrar pedidos com esse status."
- Código: 404 - Not Found

---

## Manutenção
### Estória
>  **Eu, como** Micro Serviço de Usuário do Sistema de E-commerce IBM,
>
>  **Quero** realizar a manutenção de pedidos no sistema IBM Shop.

---

### Cenários

---

### Cenário 1: Inserir um pedido
#### Role: Admin/User
#### Tipo de Req.: POST
#### Obrigatório: JSON válido para efetuar a requisição

- Exemplo de JSON válido:
<pre>
<code>
{
    "idUsuario": 1,
    "detalhePedido": [
        {
            "idProduto": 1,
            "quantidade": 3
        },
        {
            "idProduto": 2,
            "quantidade": 1
        }
    ]
}
</code>
</pre>

- Subtotal_pedido:
    - Para cada ``detalhe_pedido``, receberemos um ``idProduto``, dessa forma teremos acesso ao preço unitário do produto.
    - Com o preço unitário em mãos, seremos capazes de calcular o subtotal do pedido através do seguinte cálculo: subtotal_pedido = preco_unitario * quantidade_produto.

- Total_pedido:
    - Corresponde a soma de todos os ``subtotal_pedido``.

- Quantidade de estoque:
    - Quando um pedido for cadastrado, é necessário atualizar o estoque dos produtos de acordo com a quantidade de cada ``detalhe_pedido``.

- Status_pedido:
    - Gerado automáticamente com o valor default de "1".
    - Deve conter um inteiro de ‘1’ a ‘5’ para representação de Id para as fases da compra
    - Exemplo de enumeráveis para Status:
    <pre>
    <code>
    AGPAGAMENTO("1"), // Aguardando Pagamento
    EFETUADO("2"),
    PROCESSADO("3"),
    CONCLUIDO("4"),
    CANCELADO("5");
    </code>
    </pre>

---

### Cenário 2: Deletar um pedido
#### Role: Admin/User
#### Tipo de Req.: PUT

Para nível de registro, os pedidos não serão excluídos físicamente, mas sim logicamente. Isto é, os pedidos que forem excluídos, terão apenas o seus status atualizados para ``CANCELADO``.  
Essa alteração só poderá ocorrer com pedidos no staus de ``AGPAGAMENTO``.

---

## AVISO
O módulo de cálculo e implementação de descontos segue em desenvolvimento e posteriormente será adicionado a documentação de Pedidos, implicando em possíveis alterações necessárias para o funcionamento do mesmo.