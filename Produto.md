## Products API - Produto

---

## Consulta
### Estória
> **Eu, como** Microsserviço de Produto do Sistema E-commerce IBM Shop,  
> **Quero** consultar um produto e obter todos os dados no sistema IBM Shop.

---

### Cenários
### Cenário 1: Consulta por id
**Role:** Admin  
**Tipo de Req.:** GET

#### O usuário informa o id de um produto existente no sistema.
Deve retornar os dados do produto e um código de sucesso.
- Código: 200 - OK
- Retorna os seguintes dados da entidade Produto:

| Campo           | Tipo de retorno esperado                      |
|-----------------|-----------------------------------------------|
| id_produto      | Integer - Id da tabela (autoincremento)       |
| id_subcategoria | Integer - Id da subcategoria (autoincremento) |
| id_categoria    | Integer - Id da categoria (autoincremento)    |
| sku             | Integer                                       |
| nome_produto    | String                                        |
| descrição       | String                                        |
| estoque         | Integer                                       |
| data_criacao    | String                                        |
| ativo           | Boolean                                       |

#### O usuário não informa um id.
Deve retornar um código de erro e uma mensagem adequada.
- Código: 400 - Bad Request
- Mensagem: _"Desculpe, não foi possível realizar a busca. Informe um Id e tente novamente."_

#### O usuário informa um id de um produto inexistente.
Deve retornar um código de erro e uma mensagem adequada.
- Código: 404 - Not Found
- Mensagem: _"Desculpe, não foi possível encontrar nenhum Produto com esse Id. Verifique e tente novamente."_

---

### Cenário 2: Consulta por nome
**Role:** Admin e user
**Tipo de Req.:** GET

#### O usuário informa um nome com menos de 2 caracteres ou mais de 45 caracteres.
Deve retornar um código de erro e uma mensagem adequada.
- Código: 400 - Bad Request
- Mensagem: _"Desculpe, não foi possível realizar a busca. Informa um nome com, pelo menos, 2 caracteres e, no máximo, 45 caracteres."_

#### O usuário informa um nome inexistente.
Deve retornar um código de sucesso e uma lista vazia.
- Código: 200 - OK

---

### Cenário 3: Consulta por Categoria
**Role:** Admin e user
**Tipo de Req.:** GET

**Id da categoria**
- Obrigatóriamente deve ser informado na **_URL_** da requisição

#### Existem produtos na categoria informada
Deve retornar um código de sucesso e uma lista com todos os produtos pertencentes àquela categoria.
- Código: 200 - OK
- Retornar os seguintes dados de cada entidade Produto:

| Campo             | Tipo de retorno esperado                      |
|-------------------| --------------------------------------------- |
| id_produto        | Integer - Id da tabela (autoincremento)       |
| id_subcategoria   | Integer - Id da subcategoria (autoincremento) |
| id_categoria      | Integer - Id da categoria (autoincremento)    |
| sku               | Integer                                       |
| nome_produto      | String                                        |
| descrição         | String                                        |
| estoque           | Integer                                       |
| data_criacao      | String                                        |
| ativo             | Boolean                                       |

#### Não existem produtos na categoria informada
Deve retornar um código de sucesso e uma lista vazia.
- Código: 200 - OK

#### Id não informado
Deve retornar um código de erro e uma mensagem adequada.
- Código: 400 - Bad Request
- Mensagem: _"Desculpe, não foi possível realizar a busca. É necessário informar o id de uma categoria. Verifique e tente novamente"_

#### Id de uma categoria inexistente
Deve retornar um código de erro e uma mensagem adequada.
- Código: 404 - Not Found
- Mensagem: _"Desculpe, a categoria informada não existe. Informe o id de uma categoria já cadastrada no sistema e tente novamente"_

---

### Cenário 4: Consulta por Subcategoria
**Role:** Admin e user
**Tipo de Req.:** GET

**Id da subcategoria**
- Obrigatóriamente deve ser informado na **_URL_** da requisição

#### Existem produtos na subcategoria informada
Deve retornar um código de sucesso e uma lista com todos os produtos pertencentes àquela subcategoria.
- Código: 200 - OK
- Retornar os seguintes dados de cada entidade Produto:

| Campo            | Tipo de retorno esperado                      |
| ---------------- | --------------------------------------------- |
| id_produto       | Integer - Id da tabela (autoincremento)       |
| id_subcategoria  | Integer - Id da subcategoria (autoincremento) |
| id_categoria     | Integer - Id da categoria (autoincremento)    |
| sku              | Integer                                       |
| nome_produto     | String                                        |
| descrição        | String                                        |
| estoque          | Integer                                       |
| data_criacao     | String                                        |
| ativo           | Boolean                                       |

#### Não existem produtos na subcategoria informada
Deve retornar um código de sucesso e uma lista vazia.
- Código: 200 - OK

#### Id não informado
Deve retornar um código de erro e uma mensagem adequada.
- Código: 400 - Bad Request
- Mensagem: _"Desculpe, não foi possível realizar a busca. É necessário informar o id de uma subcategoria. Verifique e tente novamente"_

#### Id de uma subcategoria inexistente
Deve retornar um código de erro e uma mensagem adequada.
- Código: 404 - Not Found
- Mensagem: _"Desculpe, a subcategoria informada não existe. Informe o id de uma subcategoria já cadastrada no sistema e tente novamente"_

---

## Manutenção
### Estória
> **Eu, como** operador (usuário) do sistema IBM Shop,  
> **Quero** realizar a manutenção dos produtos no sistema IBM Shop.

### Cenários
#### Cenário 1: Cadastrar Produto
**Role:** Admin  
**Tipo de Req.:** POST

**Id Categoria**
- Obrigatório
- Deve ser o id de uma categoria existente.

**Id Subcategoria**
- Opcional
- Deve ser o id de uma subcategoria existente.

**Nome**
- Obrigatório
- Deve ter, pelo menos, 2 caracteres.
- Deve ter, no máximo, 45 caracteres.

**Descrição**
- Obrigatório
- Deve ter, pelo menos, 15 caracteres.
- Deve ter, no máximo, 255 caracteres.

**Valor Unitário**
- Obrigatório
- Deve ser um valor positivo.

**SKU**
- Obrigatório
- Não pode conter o mesmo valor de um SKU já existente.

**Estoque**
- Obrigatório
- Deve ser um valor positivo.


**Data de Criação**
- Gerado automáticamente
- Formato: dd/MM/yyyy

**Ativo**
- Gerado automáticamente
- Quando o estoque do produto chegar a zero, ativo deve receber o valor 'false' automaticamente.


---

**Exemplo de uma entrada de objeto Produto válida em JSON**
<pre>
   <code>
   {
      "id_categoria": 1,
      "id_subcategoria": 1,
      "nome": "Playstation 5",
      "descricao": "Esse é o console mais recente e poderoso da família Playstation.",
      "valor_unitario": 4300.00,
      "sku": 1234,
      "estoque": 10,
   }
   </code>
</pre>

---

**Produto cadastrado com sucesso**  
Deve retornar um código de sucesso e uma mensagem adequada.
- Código: 201 - Created
- Mensagem: _"O produto foi cadastrado com sucesso!"_

**Campos obrigatórios não preenchidos**  
Deve retornar um código de erro e uma mensagem adequada.
- Código: 400 - Bad Request
- Mensagem: _"Desculpe, não foi possível cadastrar o produto. Preencha os campos obrigatórios e tente novamente."_

**Nome com tamanho inferior a 2 caracteres e maior do que 45 caracteres.**  
Deve retornar um código de erro e uma mensagem adequada.
- Código: 400 - Bad Request
- Mensagem: _"Desculpe, não foi possível cadastrar o produto. O nome precisa ter, pelo menos, 2 caracteres e, no máximo, 45 caracteres. Verifique e tente novamente."_

**Descrição com tamanho inferior a 15 caracteres e maior do que 255 caracteres.**  
Deve retornar um código de erro e uma mensagem adequada.
- Código: 400 - Bad Request
- Mensagem: _"Desculpe, não foi possível cadastrar o produto. A descrição precisa ter, pelo menos, 15 caracteres e, no máximo, 255 caracteres. Verifique e tente novamente."_

**Valor unitário menor ou igual a zero**  
Deve retornar um código de erro e uma mensagem adequada.
- Código: 400 - Bad Request
- Mensagem: _"Desculpe, não foi possível cadastrar o produto. O valor unitário do produto precisa ser um valor positivo. Verifique e tente novamente."_

**SKU já existente**  
Deve retornar um código de erro e uma mensagem adequada.
- Código: 409 - Conflict
- Mensagem: _"Desculpe, não foi possível cadastrar o produto. O SKU informado já corresponde a um Produto cadastrado no sistema. Verifique e tente novamente."_

**Estoque menor ou igual a zero**  
Deve retornar um código de erro e uma mensagem adequada.
- Código: 400 - Bad Request
- Mensagem: _"Desculpe, não foi possível cadastrar o produto. O estoque precisa ter um valor positivo. Verifique e tente novamente."_

**Id de uma Subcategoria inexistente**  
Deve retornar um código de erro e uma mensagem adequada.
- Código: 404 - Not Found
- Mensagem: _"Desculpe, não foi possível cadastrar o produto. O Id de Subcategoria informado não corresponde a nenhuma Subcategoria cadastrada no sistema. Verifique e tente novamente."_

**Id de uma Categoria inexistente**  
Deve retornar um código de erro e uma mensagem adequada.
- Código: 404 - Not Found
- Mensagem: _"Desculpe, não foi possível cadastrar o produto. O Id de Categoria informado não corresponde a nenhuma Categoria cadastrada no sistema. Verifique e tente novamente."_

#### Cenário 2: Desativar Produto
**Role:** Admin  
**Tipo de Req.:** DELETE

> Deleção Lógica: O atributo ``ativo`` de ``Produto`` deve receber o valor ``false``.

**Produto desativado/excluído com sucesso**  
Deve retornar um código de sucesso e uma mensagem apropriada.
- Código: 200 - OK
- Mensagem: _"Produto desativado com sucesso!"_

**Id inexistente, inválido ou não informado**  
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 404 - Not Found
- Mensagem: _"Não existe nenhum produto com esse id. Verifique e tente novamente."_

**Tentativa de desativar/excluir um produto que já está desativada:**  
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 409 - Conflict
- Mensagem: _"Este produto já está desativado."_

#### Cenário 3: Reativar Produto
**Role:** Admin  
**Tipo de Req.:** PATCH

> O atributo ``ativo`` de ``Produto`` deve receber o valor ``true``.

**Produto reativado com sucesso**  
Deve retornar um código de sucesso e uma mensagem apropriada.
- Código: 200 - OK
- Mensagem: _"O produto foi reativado com sucesso!"_

**Id inexistente, inválido ou não informado**  
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 404 - Not Found
- Mensagem: _"Não existe nenhum produto com esse id. Verifique e tente novamente."_

**Tentativa de reativar um produto que já está ativo:**  
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 409 - Conflict
- Mensagem: _"Este produto já está ativo."_

**Tentativa de reativar um produto que está com o estoque zerado:**  
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 400 - Bad Request
- Mensagem: _"Não é possível reativar um produto que possui estoque igual a zero. Adicione novos produtos ao estoque e tente novamente."_