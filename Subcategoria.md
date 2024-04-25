## Products API - Subcategoria

---

## Consulta
### Estória
> **Eu, como** Usuário do Sistema E-commerce IBM Shop,  
> **Quero** consultar uma subcategoria e obter todos os dados no sistema IBM Shop.

---
### Cenários
### Cenário 1: Buscar todas as subcategorias
**Role:** Admin / User
**Tipo de Req.:** GET

#### Existem subcategorias cadastradas no sistema.
Deve retornar um código de sucesso e uma lista com todas as subcategoria existente no sistema.
- Código: 200 - OK
- Retornar os seguintes dados de cada entidade Subcategoria:

| Campo                  | Tipo de retorno esperado                 |
| ---------------------- | ---------------------------------------- |
| id_subcategoria        | Integer - Id da tabela (autoincremento)  |
| nome_subcategoria      | String                                   |
| descricao_subcategoria | String                                   |
| id_categoria           | Integer - Id da tabela (autoincremento)  |

#### Não existem subcategorias cadastradas no sistema.
Deve retornar um código de sucesso e uma lista vazia.
- Código: 200 - OK

---

### Cenário 2: Buscar por categoria
**Role:** Admin / User
**Tipo de Req.:** GET

**Id da categoria**
- Obrigatóriamente deve ser informado na **_URL_** da requisição

#### Existem subcategorias na categoria informada
Deve retornar um código de sucesso e uma lista com todas as subcategorias pertencentes àquela categoria.
- Código: 200 - OK
- Retornar os seguintes dados de cada entidade subcategoria:

| Campo                  | Tipo de retorno esperado                 |
| ---------------------- | ---------------------------------------- |
| id_subcategoria        | Integer - Id da tabela (autoincremento)  |
| nome_subcategoria      | String                                   |
| descricao_subcategoria | String                                   |
| id_categoria           | Integer - Id da tabela (autoincremento)  |

#### Não existem subcategorias na categoria informada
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

## Manutenção
### Estória
> **Eu, como** Usuário do Sistema E-commerce IBM Shop,  
> **Quero** realizar a manutenção das subcategorias do sistema IBM Shop.

---

### Cenários
### Cenário 1: Cadastrar subcategoria
**Role:** Admin  
**Tipo de Req.:** POST

**nome_subcategoria**
- Obrigatório
- Deve ter, pelo menos, 3 caracteres.
- Deve ter, no máximo, 45 caracteres.

**descricao_subcategoria**
- Obrigatório
- Deve ter, pelo menos, 15 caracteres.
- Deve ter, no máximo, 255 caracteres.

**id_categoria**
- Obrigatório
- Deve ser, obrigatóriamente, o id de uma categoria já existente no sistema.

---

**Exemplo de uma entrada de objeto Subategoria válida em JSON**
<pre>
   <code>
   {
      "nome_subcategoria": "Celulares",
      "descricao_subcategoria": "Já pensou como seria incrível ter computadores super potentes na palma da sua mão? Pois é, isso não é mais uma coisa de filme futurista.",
      "id_categoria": 1
   }
   </code>
</pre>

---

**Subcategoria cadastrada com sucesso**
Deve retornar um código de sucesso e uma mensagem adequada.
- Código: 201 - Created
- Mensagem: _"A subcategoria foi cadastrada com sucesso!"_

**Campos obrigatórios não preenchidos**  
Deve retornar um código de erro e uma mensagem adequada.
- Código: 400 - Bad Request
- Mensagem: _"Desculpe, não foi possível cadastrar a subcategoria. Preencha os campos obrigatórios e tente novamente."_

**Nome com tamanho inferior a 3 caracteres e maior do que 45 caracteres.**  
Deve retornar um código de erro e uma mensagem adequada.
- Código: 400 - Bad Request
- Mensagem: _"Desculpe, não foi possível cadastrar a subcategoria. O nome precisa ter, pelo menos, 2 caracteres e, no máximo, 45 caracteres. Verifique e tente novamente."_

**Descrição com tamanho inferior a 15 caracteres e maior do que 255 caracteres.**  
Deve retornar um código de erro e uma mensagem adequada.
- Código: 400 - Bad Request
- Mensagem: _"Desculpe, não foi possível cadastrar a subcategoria. A descrição precisa ter, pelo menos, 15 caracteres e, no máximo, 255 caracteres. Verifique e tente novamente."_

**Id de uma categoria inexistente**
Deve retornar um código de erro e uma mensagem adequada.
- Código: 404 - Bad Request
- Mensagem: _"Desculpe, não foi possível cadastrar a subcategoria. O id de categoria informado deve, obrigatóriamente, corresponder a uma categoria já existente no sistema. Verifique e tente novamente."_

**Id de categoria não informado**  
Deve retornar um código de erro e uma mensagem adequada.
- Código: 404 - Not Found
- Mensagem: _"Desculpe, não foi possível cadastrar a subcategoria. É necessário informar o id de uma categoria. Verifique e tente novamente."_

---

### Cenário 2: Atualizar subcategoria
**Role:** Admin  
**Tipo de Req.:** PUT

**Id da subcategoria**
- Obrigatóriamente deve ser informado na **_URL_** da requisição

**nome_subcategoria**
- Deve ter, pelo menos, 3 caracteres.
- Deve ter, no máximo, 45 caracteres.

**descricao_subcategoria**
- Deve ter, pelo menos, 15 caracteres.
- Deve ter, no máximo, 255 caracteres.

**id_categoria**
- Deve ser, obrigatóriamente, o id de uma categoria já existente no sistema.

---

**Exemplo de uma entrada de objeto Subategoria válida em JSON**  
Não necessariamente o usuário precisa atualizar todas as 3 informações.

<pre>
   <code>
   {
      "nome_subcategoria": "Celulares",
      "descricao_subcategoria": "Já pensou como seria incrível ter computadores super potentes na palma da sua mão? Pois é, isso não é mais uma coisa de filme futurista.",
      "id_categoria": 1
   }
   </code>
</pre>

---

**Subcategoria atualizada com sucesso**
Deve retornar um código de sucesso e uma mensagem adequada.
- Código: 201 - Created
- Mensagem: _"A subcategoria foi atualizada com sucesso!"_

**Nome com tamanho inferior a 3 caracteres e maior do que 45 caracteres.**  
Deve retornar um código de erro e uma mensagem adequada.
- Código: 400 - Bad Request
- Mensagem: _"Desculpe, não foi possível atualizar a subcategoria. O nome precisa ter, pelo menos, 2 caracteres e, no máximo, 45 caracteres. Verifique e tente novamente."_

**Descrição com tamanho inferior a 15 caracteres e maior do que 255 caracteres.**  
Deve retornar um código de erro e uma mensagem adequada.
- Código: 400 - Bad Request
- Mensagem: _"Desculpe, não foi possível atualizar a subcategoria. A descrição precisa ter, pelo menos, 15 caracteres e, no máximo, 255 caracteres. Verifique e tente novamente."_

**Id de uma categoria inexistente**
Deve retornar um código de erro e uma mensagem adequada.
- Código: 404 - Bad Request
- Mensagem: _"Desculpe, não foi possível atualizar a subcategoria. O id de categoria informado deve, obrigatóriamente, corresponder a uma categoria já existente no sistema. Verifique e tente novamente."_

**Id de categoria não informado**  
Deve retornar um código de erro e uma mensagem adequada.
- Código: 404 - Not Found
- Mensagem: _"Desculpe, não foi possível atualizar a subcategoria. É necessário informar o id de uma categoria. Verifique e tente novamente."_

---

### Cenário 3: Deletar categoria
**Role:** Admin  
**Tipo de Req.:** PUT

**Id da categoria**
- Obrigatóriamente deve ser informado na **_URL_** da requisição

**Subcategoria deletada com sucesso**  
Deve retornar um código de sucesso e uma mensagem adequada.
- Código: 200 - OK
- Mensagem: _"A subcategoria foi deletada com sucesso!"_

**Id de uma subcategoria inexistente**  
Deve retornar um código de erro e uma mensagem adequada.
- Código: 404 - Not Found
- Mensagem: _"Desculpe, não foi possível deletar a subcategoria. O id informado não corresponde a nenhuma subcategoria cadastrada no sistema. Verifique e tente novamente."_

**Id não informado**  
Deve retornar um código de erro e uma mensagem adequada.
- Código: 404 - Not Found
- Mensagem: _"Desculpe, não foi possível deletar a subcategoria. É necessário informar o id da subcategoria que deseja deletar. Verifique e tente novamente."_