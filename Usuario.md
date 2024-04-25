## User API - Usuario

---

## Consulta

### Estória
>  **Eu, como** Micro Serviço de Usuário do Sistema de E-commerce IBM,
>
>  **Quero** consultar um usuário e obter todos os dados no sistema IBM Shop.

---

### **Cenários**

### **Cenário 1:** Consulta por Id
**Role:** Admin  
**Tipo de Req.:** GET

**O usuário informa um id existente de um usuário ativo no sistema.**  
Deve retornar os dados do usuário e um código de sucesso.
- Código: 200 - OK
- Retorna os seguintes dados da entidade Usuario:

  | Campo            | Valor esperado                |
  |------------------|-------------------------------|
  | id_usuario       | Id da tabela (autoincremento) |
  | nome             | Nome completo do usuário      |
  | nome_social      | nome_social do usuário        |
  | telefone         | Telefone do usuário           |
  | email            | Email do usuário              |
  | cpf              | CPF do usuário                |
  | data_nascimento  | Data de nascimento do usuário |
  | data_criacao     | Data da criação do usuário    |
  | data_modificacao | Data de update do usuário     |

**O usuário informa um id inexistente ou o id de um usuário inativo no sistema.**  
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 404
- Mensagem: _“Desculpe, não foi possível encontrar um usuário com este id. Verifique e tente novamente.”_

---

### **Cenário 2:** Consulta por CPF
**Role:** Admin  
**Tipo de Req.:** GET

**O usuário informa o CPF de um usuário ativo no sistema.**  
Deve retornar os dados do usuário e um código de sucesso.
- 200 - OK
- Retorna os seguintes dados da entidade Usuario:

  | Campo            | Valor esperado                |
  |------------------|-------------------------------|
  | id_usuario       | Id da tabela (autoincremento) |
  | nome             | Nome completo do usuário      |
  | nome_social      | nome_social do usuário        |
  | telefone         | Telefone do usuário           |
  | email            | Email do usuário              |
  | cpf              | CPF do usuário                |
  | data_nascimento  | Data de nascimento do usuário |
  | data_criacao     | Data da criação do usuário    |
  | data_modificacao | Data de update do usuário     |

**O usuário informa um CPF inexistente, inválido ou de um usuário inativo no sistema.**  
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 404 - Not Found
- Mensagem: _“Desculpe, não foi possível encontrar um usuário com este cpf. Verifique e tente novamente.”_

| Exemplo de **formato** válido de CPF |
|:------------------------------------:|
|            123.456.789-10            |

---

### **Cenário 3:** Consulta por nome
**Role:** Admin  
**Tipo de Req.:** GET

**O usuário informa um nome existente e válido.**  
Deve retornar os dados dos usuários e um código de sucesso.
- Código: 200 - OK
- Retorna os seguintes dados da entidade Usuario, para **todos** os registros encontrados de usuários que estão ativos no sistema, ou uma **lista vazia** caso nenhum usuário com nome correspondente seja encontrado:

  | Campo            | Valor esperado                |
  |------------------|-------------------------------|
  | id_usuario       | Id da tabela (autoincremento) |
  | nome             | Nome completo do usuário      |
  | nome_social      | nome_social do usuário        |
  | telefone         | Telefone do usuário           |
  | email            | Email do usuário              |
  | cpf              | CPF do usuário                |
  | data_nascimento  | Data de nascimento do usuário |
  | data_criacao     | Data da criação do usuário    |
  | data_modificacao | Data de update do usuário     |  


---

## Manutenção

### Estória
>  **Eu, como** operador (Usuário) do Sistema de E-commerce IBM Shop,
>
>  **Quero** realizar, via tela, manutenção de usuário no Sistema IBM Shop.

---

### **Cenários**

### **Cenário 1:** Cadastrar usuário
**Role:** User  
**Tipo de Req.:** POST

**Nome**
- Obrigatório
- Deve ter, pelo menos, 2 caracteres.
- Deve ter, no máximo, 255 caracteres.

**Nome Social**
- Opcional
- Se presente, deve ter, pelo menos, 2 caracteres.
- Deve ter, no máximo, 255 caracteres.

**CPF**
- Obrigatório
- Deve estar em um formato válido.

  | Exemplo de **formato** válido de CPF |
  |:------------------------------------:|
  |            123.456.789-10            |

**Data de Nascimento**
- Obrigatório
- Deve estar em um formato válido.

  | Exemplo de **formato** válido de Data de Nascimento |
  |:---------------------------------------------------:|
  |                     dd/MM/yyyy                      |

**Telefone**
- Opcional
- Deve estar em um formato válido.

  | Exemplos de **formato** válido de Telefone |
  |:------------------------------------------:|
  |            +xxx (xx) xxxxx-xxxx            |
  |            +xxx (xx) xxxx-xxxx             |
  |            +xx (xx) xxxxx-xxxx             |
  |             +xx (xx) xxxx-xxxx             |

**E-mail**
- Obrigatório
- Deve estar em um formato válido.

  | Exemplo de **formato** válido de E-mail |
  |:---------------------------------------:|
  |            exemplo@mail.com             |

**Data Criação**
- Gerado automáticamente no momento do cadastro.
- Não deve ser inserido pelo próprio usuário.
- Deve ser a data atual do momento do cadastro.

**Data Modificação**
- Gerado automáticamente no momento do cadastro.
- Não deve ser inserido pelo próprio usuário.
- Inicialmente, terá um valor igual a data de cadastro. Posteriormente a data de modificação será alterada sempre que as informações do usuário forem atualizadas.

**Ativo**
- Gerado automáticamente
- Não deve ser inserido pelo próprio usuário.
- Inicialmente, será 'true'. Posteriormente esse valor poderá ser alterado para 'false' durante o [Cenário 3: Excluir Usuário]()

---

**Exemplo de uma entrada de objeto Usuario válida em JSON**
<pre>
   <code>
      {
         "nome": "Nome Completo",
         "nome_social": "O nome social é como a pessoa prefere ser chamada",
         "telefone": "+055 (11) 12345-1234",
         "email": "exemplo@mail.com",
         "cpf": "455.449.218-49",
         "data_nascimento": "31/12/2001"
      }
   </code>
</pre>

**Usuário cadastrado com sucesso**  
Deve retornar um código de sucesso e uma mensagem apropriada.
- Código: 201 - Created
- Mensagem: _"Usuário cadastrado com sucesso!"_

**Campos obrigatórios não preenchidos**  
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 400 - Bad Request
- Mensagem: _"Não foi possível cadastrar o usuário. O campo ``nome_do_campo`` é obrigatório. Verifique e tente novamente."_

**Usuário já existente**  
O usuário tenta cadastrar um usuário com um CPF que já está cadastrado no sistema.  
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 409 - Conflict
- Mensagem: _"Não foi possível cadastrar o usuário. Já existe um usuário cadastrado com esse CPF. Verifique e tente novamente."_

---

### **Cenario 2:** Editar usuário
**Role:** User  
**Tipo de Req.:** UPDATE

**Exemplo de uma entrada de objeto Usuario válida em JSON**
<pre>
   <code>
      {
         "nome": "Nome Completo",
         "nome_social": "O nome social é como a pessoa prefere ser chamada",
         "telefone": "+055 (11) 12345-1234",
         "email": "exemplo@mail.com",
         "data_nascimento": "31/12/2001"
      }
   </code>
</pre>

**Usuário atualizado com sucesso**  
Deve retornar um código de sucesso e uma mensagem apropriada.
- Código: 200 - OK
- Mensagem: _"Usuário atualizado com sucesso!"_

**O usuário informa um id inexistente, inválido ou de um usuário inativo**  
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 404 - Not Found
- Mensagem: _"Não existe nenhum usuário com esse id. Verifique e tente novamente."_

**Valores com formato válido**  
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 400 - Bad Request
- Mensagem: _"Não foi possível atualizar as suas informações. O campo [nome_do_campo] está em um formato inválido. Verifique e tente novamente."_

---

### **Cenario 3:** Excluir usuário
**Role:** User  
**Tipo de Req.:** DELETE

**Usuário desativado/excluído com sucesso**  
Deve retornar um código de sucesso e uma mensagem apropriada.
- Código: 200 - OK
- Mensagem: _"A conta desativada com sucesso!"_

**Id inexistente, inválido ou não informado**  
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 404 - Not Found
- Mensagem: _"Não existe nenhum usuário com esse id. Verifique e tente novamente."_

**Exclusão lógica de dados**
>Ao excluir um usuário, os dados pessoais dele, bem como o endereço atrelado a ele, não devem ser excluídos >físicamente do banco de dados.  
>Para executar a exclusão lógica dos dados do usuário desejado, altere o valor do atributo ``ativo`` para ``false``. Isso irá simbolizar que aquele usuário não está inativo no sistema.

**Tentativa de desativar/excluir a conta de um usuário que já está desativada:**  
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 409 - Conflict
- Mensagem: _"Este usuário já está com a conta desativada."_


---

### **Cenário 4:** Reativar usuário
**Role:** User  
**Tipo de Req.:** UPDATE

>Deve ser possível reativar o registro de um usuário que está desativado.  
>Nesse caso, o atributo ``ativo`` do usuário que se deseja reativar, deve ter o seu valor modificado de ``false`` para ``true``.  
>Em outras palavras, ``ativo = false --> ativo = true``.

**Usuário reativado com sucesso**  
Deve retornar um código de sucesso e uma mensagem apropriada.
- Código: 200 - OK
- Mensagem: _"A conta foi reativada com sucesso!"_

**Id inexistente, inválido ou não informado**  
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 404 - Not Found
- Mensagem: _"Não existe nenhum usuário com esse id. Verifique e tente novamente."_

**Tentativa de reativar a conta de um usuário que já está ativa:**  
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 409 - Conflict
- Mensagem: _"Este usuário já possui está com a conta ativa."_

---
