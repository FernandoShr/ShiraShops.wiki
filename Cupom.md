## Discount API - Cupom

---

## Entidade Cupom
| Tipo       | Atributo          | Nullable | Unique | Number attributes       |
|------------|-------------------|----------|--------|-------------------------|
| Long       | id                | false    | true   | x                       |
| String     | codigo            | false    | true   | x                       |
| BigDecimal | percentual        | false    | false  | precision: 3, scale: 2  |
| Integer    | qtdMinimaProdutos | true     | false  | precision: 2            |
| BigDecimal | valorMinimoPedido | true     | false  | precision: 10, scale: 2 |
| BigDecimal | descontoMaximo    | true     | false  | precision: 10, scale: 2 |
| LocalDate  | dataCriacao       | false    | false  | x                       |
| LocalDate  | dataExpiracao     | false    | false  | x                       |
| Boolean    | ativo             | false    | false  | x                       |

---

## Operações

### Save Cupom
**Tipo da Req.:** POST

#### Exemplo de Entrada (JSON)
<pre>
<code>
   {
        "codigo": "10OFF",
        "percentual": 0.1,
        "qtdMinimaProdutos": null,
        "valorMinimoPedido": null,
        "descontoMaximo": null,
        "dataExpiracao": "30/06/2023"
    }
</code>
</pre>

#### Validações

codigo
- Obrigatório
- Único
- Não podem existir dois cupons com o mesmo código.

percentual
- Obrigatório

qtdMinimaProdutos
- Opcional

valorMinimoPedido
- Opcional

descontoMaximo
- Opcional

dataExpiracao
- Obrigatório
- Deve ser uma data posterior a data atual

#### Retornos

**Cupom cadastrado com sucesso**  
Deve retornar um código de sucesso e uma mensagem apropriada.
- Código: 201
- Mensagem: _"Cupom cadastrado com sucesso."_

**Campos obrigatórios não preenchidos**  
Deve retornar um código de erro e uma mensagem apropriada.

- Código: 400 - Bad Request
- Mensagem: _"Campos obrigatório não foram preenchidos."_

**Cupom já existente**  
Um cupom será considerado igual ao outro se:
- Ambos apresentarem o mesmo código.

Deve retornar um código de erro e uma mensagem apropriada.
- Código: 409 - Conflict
- Mensagem: _"Já existe um cupom com esse código."_

---

### Editar Cupom
**Tipo de Req**.: PUT  
**Necessário**: Id do cupom a ser atualizado.

#### Exemplo de Entrada (JSON)
<pre>
<code>
   {
        "codigo": "40OFF",
        "percentual": 0.4,
        "descontoMaximo": 10,
        "dataExpiracao": "12/06/2023",
        "ativo": false
    }
    //Atributos válidos a alteração são codigo, percentual, dataExpiração e descontoMaximo.
</code>
</pre>

#### Validações
codigo
- Obrigatório

percentual
- Obrigatório

dataExpiração
- Obrigatório
- Deve ser uma data posterior a data atual

#### Retornos
**Cupom atualizado com sucesso.**
- Código: 200 - OK
- Mensagem: "Cupom atualizado com sucesso!"

**Campos obrigatórios não preenchidos**
- Código: 400 - Bad Request
- Mensagem: "Não foi possível atualizar o cupom, porque existem campos que não foram preenchidos. Verifique e tente novamente."

**Codigo de Cupom inexistente.**
- Código: 404 - Not Found
- Mensagem: "Não existe nenhum cupom com esse codigo. Verifique e tente novamente."

**Cupom ja existente**
- Código: 409 - Conflict
- Mensagem: "Você já possui um cupom cadastrado com esse codigo. Altere o codigo de algum deles e tente novamente."

---

### Desativar Cupom
**Tipo de Req.:** UPDATE  
**Necessário:** Id do Cupom a ser desativado.

#### Validações
O Cupom que está sendo desativado deve ter seu campo ``isActive`` alterado para ``false``.

#### Retornos
**Cupom desativado com sucesso**  
Deve retornar um código de sucesso e uma mensagem apropriada.
- Código: 200
- Mensagem: _"Cupom desativado com sucesso"_

**Id inexistente**  
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 404
- Mensagem: _"Não foi possível encontrar um Cupom com esse ID."_

**Cupom já está desativado**  
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 409
- Mensagem: _"Esse cupom já está desativado."_

---

### Ativar Cupom
**Tipo de Req.:** PUT
**Necessário:** Id do Cupom a ser ativado.

#### Validações
O Cupom que irá ser ativado deve ter seu campo ``isActive`` alterado para ``true``.

#### Retornos
**Cupom ativado com sucesso**  
Deve retornar um código de sucesso e uma mensagem apropriada.
- Código: 200 - OK
- Mensagem: _"Cupom ativado com sucesso"_

**Id inexistente**  
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 404 - Not Found
- Mensagem: _"Não foi possível encontrar um Cupom com esse ID."_

**Cupom já está ativo**  
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 409 - Conflict
- Mensagem: _"Esse cupom já está ativo."_
---

### Buscar Cupom por ID

**Tipo de Req.:** GET

**Necessário:** Id do Cupom a ser encontrado.

#### Retornos

**Cupom encontrado com sucesso**.

Deve retornar um código de sucesso juntamente com as informações do Cupom.


* Código 200 - ok
* Informações esperada no retorno:


#### Exemplo de Entrada (JSON)
<pre>
<code>

   {
        "id":1,
        "codigo": "40OFF",
        "percentual": 0.4,
        "descontoMaximo": 10,
        "valorMinimoPedido":22.30,
        "qtdMinimaProdutos" : 5,
        "dataCriacao": "11/06/2023",
        "dataExpiracao": "12/06/2023",
        "ativo": false
         
    }
 
 
</code>
</pre>

**Id de Cupom inexistente.**

Deve retornar um código de erro e uma mensagem apropriada.

* Código: 400 - Not Found
* Mensagem: "Não foi possível encontrar um Cupom com esse id. Verifique e tente novamente."

---

### Buscar Cupom por Código de Cupom

**Tipo de Req.:** GET

**Necessário:** Código do Cupom a ser encontrado.

#### Retornos

**Cupom encontrado com sucesso**.

Deve retornar um código de sucesso juntamente com as informações do Cupom.


* Código 200 - ok
* Informações esperada no retorno:


#### Exemplo de Entrada (JSON)
<pre>
<code>

   {
        "id":1,
        "codigo": "40OFF",
        "percentual": 0.4,
        "descontoMaximo": 10,
        "valorMinimoPedido":22.30,
        "qtdMinimaProdutos" : 5,
        "dataCriacao": "11/06/2023",
        "dataExpiracao": "12/06/2023",
        "ativo": false
         
    }
 
 
</code>
</pre>

**Código de Cupom inexistente.**

Deve retornar um código de erro e uma mensagem apropriada.

* Código: 400 - Not Found
* Mensagem: "Não foi possível encontrar um Cupom com esse id. Verifique e tente novamente."

---
