## Products API - Categoria

---

# Sumário
1. [Modelo de Banco de Dados](https://github.ibm.com/Caio-Figueiredo-de-Souza/ibmshop-wiki/wiki/Categoria#modelo-de-banco-de-dados)
2. [Consulta](https://github.ibm.com/Caio-Figueiredo-de-Souza/ibmshop-wiki/wiki/Categoria#consulta)
    - [Cenário 1: Consultar todas as categorias](https://github.ibm.com/Caio-Figueiredo-de-Souza/ibmshop-wiki/wiki/Categoria#cen%C3%A1rio-1-consultar-todas-as-categorias)
3. [Manutenção](https://github.ibm.com/Caio-Figueiredo-de-Souza/ibmshop-wiki/wiki/Categoria#manuten%C3%A7%C3%A3o)
    - [Cenário 1: Cadastrar categoria](https://github.ibm.com/Caio-Figueiredo-de-Souza/ibmshop-wiki/wiki/Categoria#cen%C3%A1rio-1-cadastrar-categoria)
    - [Cenário 2: Atualizar categoria](https://github.ibm.com/Caio-Figueiredo-de-Souza/ibmshop-wiki/wiki/Categoria#cen%C3%A1rio-2-atualizar-categoria)
    - [Cenário 3: Deletar categoria](https://github.ibm.com/Caio-Figueiredo-de-Souza/ibmshop-wiki/wiki/Categoria#cen%C3%A1rio-3-deletar-categoria)

---

## Modelo de Banco de Dados
Aqui vocês podem encontrar todas as entidades do banco de dados, seus atributos e os seus relacionamentos.

![Modelo DB V004 - Atibuto 'ativo' em Produto](https://github.ibm.com/Caio-Figueiredo-de-Souza/ibmshop-wiki/wiki/resources/images/database/modelo_db.png?raw=true)

---

## Consulta
### Estória
> **Eu, como** Usuário do Sistema E-commerce IBM Shop,  
> **Quero** consultar uma categoria e obter todos os dados no sistema IBM Shop.

---

### Cenários
### Cenário 1: Consultar todas as categorias
**Role:** Admin e User  
**Tipo de Req.:** GET

#### Existem categorias cadastradas no sistema.
Deve retornar um código de sucesso e uma lista com todas as categoria existente no sistema.
- Código: 200 - OK
- Retornar os seguintes dados de cada entidade Categoria:

| Campo          | Tipo de retorno esperado                |
| -------------- | --------------------------------------- |
| id_categoria   | Integer - Id da tabela (autoincremento) |
| nome_categoria | String                                  |

#### Não existem categorias cadastradas no sistema.
Deve retornar um código de sucesso e uma lista vazia.
- Código: 200 - OK

---

## Manutenção
### Estória
> **Eu, como** Usuário do Sistema E-commerce IBM Shop,  
> **Quero** realizar a manutenção das categorias do sistema IBM Shop.

---

### Cenários
### Cenário 1: Cadastrar categoria
**Role:** Admin  
**Tipo de Req.:** POST

**nome_categoria**
- Obrigatório
- Deve ter, pelo menos, 3 caracteres.
- Deve ter, no máximo, 45 caracteres.

---

**Exemplo de uma entrada de objeto Categoria válida em JSON**
<pre>
   <code>
   {
      "nome_categoria": "Eletrônicos"
   }
   </code>
</pre>

---

**Categoria cadastrada com sucesso**
Deve retornar um código de sucesso e uma mensagem adequada.
- Código: 201 - Created
- Mensagem: _"A categoria foi cadastrada com sucesso!"_

**Campos obrigatórios não preenchidos**  
Deve retornar um código de erro e uma mensagem adequada.
- Código: 400 - Bad Request
- Mensagem: _"Desculpe, não foi possível cadastrar a categoria. Preencha os campos obrigatórios e tente novamente."_

**Nome com tamanho inferior a 3 caracteres e maior do que 45 caracteres.**  
Deve retornar um código de erro e uma mensagem adequada.
- Código: 400 - Bad Request
- Mensagem: _"Desculpe, não foi possível cadastrar a categoria. O nome precisa ter, pelo menos, 2 caracteres e, no máximo, 45 caracteres. Verifique e tente novamente."_

---

### Cenário 2: Atualizar categoria
**Role:** Admin  
**Tipo de Req.:** PUT

**Id da categoria**
- Obrigatóriamente deve ser informado na **_URL_** da requisição

**Nome da Categoria**
- Deve ter, pelo menos, 3 caracteres.
- Deve ter, no máximo, 45 caracteres.

---

**Exemplo de uma entrada de objeto Categoria válida em JSON**

<pre>
   <code>
   {
      "nome_categoria": "Eletrônicos"
   }
   </code>
</pre>

---

**Categoria atualizada com sucesso**  
Deve retornar um código de sucesso e uma mensagem adequada.
- Código: 200 - OK
- Mensagem: _"A categoria foi atualizada com sucesso!"_

**Id de uma Categoria inexistente**  
Deve retornar um código de erro e uma mensagem adequada.
- Código: 404 - Not Found
- Mensagem: _"Desculpe, não foi possível atualizar a categoria. O id informado não corresponde a nenhuma Categoria cadastrada no sistema. Verifique e tente novamente."_

**Id não informado**  
Deve retornar um código de erro e uma mensagem adequada.
- Código: 404 - Not Found
- Mensagem: _"Desculpe, não foi possível atualizar a categoria. É necessário informar o id da categoria que deseja atualizar. Verifique e tente novamente."_

**Nome com tamanho inferior a 3 caracteres e maior do que 45 caracteres.**  
Deve retornar um código de erro e uma mensagem adequada.
- Código: 400 - Bad Request
- Mensagem: _"Desculpe, não foi possível atualizar a categoria. O nome precisa ter, pelo menos, 2 caracteres e, no máximo, 45 caracteres. Verifique e tente novamente."_

---

### Cenário 3: Deletar categoria
**Role:** Admin  
**Tipo de Req.:** DELETE

**Id da categoria**
- Obrigatóriamente deve ser informado na **_URL_** da requisição

**Categoria deletada com sucesso**  
Deve retornar um código de sucesso e uma mensagem adequada.
- Código: 200 - OK
- Mensagem: _"A categoria foi deletada com sucesso!"_

**Id de uma Categoria inexistente**  
Deve retornar um código de erro e uma mensagem adequada.
- Código: 404 - Not Found
- Mensagem: _"Desculpe, não foi possível deletar a categoria. O id informado não corresponde a nenhuma Categoria cadastrada no sistema. Verifique e tente novamente."_

**Id não informado**  
Deve retornar um código de erro e uma mensagem adequada.
- Código: 404 - Not Found
- Mensagem: _"Desculpe, não foi possível deletar a categoria. É necessário informar o id da categoria que deseja deletar. Verifique e tente novamente."_