## User API - Endereço

---

## Entidade Endereço
| Atributo    | Tipo    | Obrigatório | Tam. Máximo |
|-------------|---------|-------------|-------------|
| id          | Integer | True        | -           |
| padrao      | Boolean | True        | -           |
| apelido     | String  | True        | 45 char     |
| cep         | String  | True        | -           |
| rua         | String  | True        | 45 char     |
| numero      | String  | True        | 10 char     |
| complemento | String  | **False**   | 45 char     |
| bairro      | String  | True        | 45 char     |
| referencia  | String  | **False**   | 45 char     |
| cidade      | String  | True        | 45 char     |
| estado      | String  | True        | 45 char     |
| usuario     | Usuario | True        | -           |
| pais        | Pais    | True        | -           |

---

## Operações

## Save Endereço
**Tipo de Req.: POST**

#### Exemplo de Entrada (JSON)
<pre>
   <code>
      {
         "idUsuario": 1,
         "padrao": true,
         "apelido": "apelido",
         "cep": "cep",
         "rua": "rua",
         "numero": "numero",
         "complemento": "complemento",
         "bairro": "bairro",
         "referencia": "referencia",
         "cidade": "cidade",
         "estado": "estado",
         "pais": {
            "nome": "nome",
            "codigo": "+123"
         }
      }
   </code>
</pre>

### Validações

#### padrao
> Indica se este é o endereço padrão do usuário.

- Opcional
    - Se o campo ``padrao`` não for informado no momento do cadastro, mas este for o primeiro endereço cadastrado do usuário, este campo deve receber o valor ``true`` automáticamente.
    - Se o campo ``padrao`` não for informado no momento do cadastro, este campo recebe o valor ``false`` automaticamente.
- Único
    - Apenas um endereço de um mesmo usuário pode apresentar ``true`` neste campo.
    - Se o campo ``padrao`` for informado com valor ``true``, mas o usuário já possui um endereço definido como padrão, o endereço antigo tem seu campo ``padrao`` alterado para ``false`` e o endereço novo passa a ser o padrão.

#### apelido
- Obrigatório
- Único
    - Um usuário não pode definir um mesmo apelido para endereços diferentes. Cada endereço atrelado a um determinado usuário deve ter um apelido exclusivo.
- Máx: 45 char

#### cep
- Obrigatório
- Deve estar em um formato válido
  | Exemplo de **formato** de CEP válido |
  | :----------------------------------: |
  | 12345-678                            |

#### rua
- Obrigatório
- Máx: 45 char

#### numero
- Obrigatório
- Máx: 10 char

#### complemento
- Opcional
- Máx: 45 char

#### bairro
- Obrigatorio
- Máx: 45 char

#### referencia
- Opcional
- Máx: 45 char

#### cidade
- Obrigatório
- Máx: 45 char

#### estado
- Obrigatório
- Máx: 45 char

#### idUsuario
- Obrigatório
- Deve ser um usuário existente.

#### pais.nome
- Obrigatório
- Máx: 45 char

#### pais.codigo
- Obrigatório
- Máx: 45 char
- Deve estar em um formato válido

| Exemplo de **formato** de código de país válido |
|:-----------------------------------------------:|
|                       +12                       |
|                      +123                       |

### Códigos de Retorno

#### Endereço cadastrado com sucesso
Deve retornar um código de sucesso e uma mensagem apropriada.
- Código: 201 - Created
- Mensagem: _"Endereço cadastrado com sucesso!"_

#### Campos obrigatórios não preenchidos
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 400 - Bad Request
- Mensagem: _"Não foi possível cadastrar o endereço. O campo ``nome_do_campo`` é obrigatório. Verifique e tente novamente."_

#### Endereço já existente
O usuário tenta cadastrar um endereço **exatamente igual _(mesmas informações: cep, rua, numero, complemento, bairro, cidade, estado e país)_** a um que ele já cadastrou anteriormente.  
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 409 - Conflict
- Mensagem: _"Não foi possível cadastrar o endereço. Esse endereço já está cadastrado. Verifique e tente novamente."_

#### Endereço com apelido repetido
O usuário tenta cadastrar um endereço com um apelido já usado em outro endereço cadastrado por ele anteriormente.  
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 409 - Conflict
- Mensagem: _"Não foi possível cadastrar o endereço. Você já possui um endereço com esse apelido. Insira um apelido diferente e tente novamente."_

---

## Editar Endereço
**Tipo de Req.:** UPDATE  
**Necessário:** Id do Endereço a ser atualizado.

#### Exemplo de Entrada (JSON)
<pre>
   <code>
      {
         "padrao": true,
         "apelido": "apelido",
         "cep": "cep",
         "rua": "rua",
         "numero": "numero",
         "complemento": "complemento",
         "bairro": "bairro",
         "referencia": "referencia",
         "cidade": "cidade",
         "estado": "estado"
         "idPais": 1
      }
   </code>
</pre>

### Validações

#### padrao
> Indica se este é o endereço padrão do usuário.

- Obrigatório
- Único
    - Se o endereço que está sendo editado é o endereço padrão do usuário e ele tenta modificar o campo ``padrao`` para ``false``, devem ser analisados os seguintes casos:
        - Se o usuário possui outros endereços cadastrados, um outro endereço desse usuário deve ser escolhido **automaticamente** para ser o novo endereço padrão.
            - O endereço escolhido deve ser o próximo da lista de endereços do usuário.
        - Se o usuário não possui outros endereços cadastrados, o campo ``padrao`` desse endereço não deve ser modificado e deve permanecer como ``true``.
    - Apenas um endereço de um mesmo usuário pode apresentar ``true`` neste campo.
    - Se o campo ``padrao`` for informado com valor ``true``, mas o usuário já possui um endereço definido como padrão, o endereço já cadastrado tem seu campo ``padrao`` alterado para ``false`` e este endereço passa a ser o novo endereço padrão.

#### apelido
- Obrigatório
- Único
    - Um usuário não pode definir um mesmo apelido para endereços diferentes. Cada endereço atrelado a um determinado usuário deve ter um apelido exclusivo.
- Máx: 45 char

#### cep
- Obrigatório
- Deve estar em um formato válido
  | Exemplo de **formato** de CEP válido |
  | :----------------------------------: |
  | 12345-678                            |

#### rua
- Obrigatório
- Máx: 45 char

#### numero
- Obrigatório
- Máx: 10 char

#### complemento
- Opcional
- Máx: 45 char

#### bairro
- Obrigatorio
- Máx: 45 char

#### referencia
- Opcional
- Máx: 45 char

#### cidade
- Obrigatório
- Máx: 45 char

#### estado
- Obrigatório
- Máx: 45 char

#### pais
- Obrigatório
- Se o novo país ainda não está cadastrado no banco de dados, ele deve ser cadastrado.

#### pais.nome
- Obrigatório
- Máx: 45 char

#### pais.codigo
- Obrigatório
- Máx: 45 char
- Deve estar em um formato válido

| Exemplo de **formato** de código de país válido |
|:-----------------------------------------------:|
|                       +12                       |
|                      +123                       |

### Códigos de Retorno

#### Endereço atualizado com sucesso.
Deve retornar um código de sucesso e uma mensagem apropriada.
- Código: 200 - OK
- Mensagem: _"Endereço atualizado com sucesso!"_

#### Campos obrigatórios não preenchidos.
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 400 - Bad Request
- Mensagem: _"Não foi possível atualizar o endereço, porque existem campos que não foram preenchidos. Verifique e tente novamente."_

#### Id de Endereço inexistente.
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 404 - Not Found
- Mensagem: _"Não existe nenhum endereço com esse id. Verifique e tente novamente."_

#### Apelido já em utilização.
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 409 - Conflict
- Mensagem: _"Você já possui um endereço cadastrado com esse apelido. Altere o apelido de algum deles e tente novamente."_

#### CEP em formato inválido OU código de país em formato inválido
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 422 - Unprocessable Entity
- Mensagem: _"Algum dos campos preenchidos não estão em um formato válido. Verifique e tente novamente."_

---

## Excluir Endereço
**Tipo de Req.:** DELETE  
**Necessário:** Id do endereço a ser excluído.

### Validações
- Se o usuário está excluindo o seu endereço padrão **&** ele possui outros endereços cadastrados, um outro endereço desse usuário deve ser definido como padrão automaticamente.
    - O endereço escolhido deve ser o próximo da lista de endereços do usuário.

### Retornos

#### Endereço excluído com sucesso.
Deve retornar um código de sucesso e uma mensagem apropriada.
- Código: 200 - OK
- Mensagem: _"Endereço excluído com sucesso!"_

#### Id de endereço inexistente.
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 404 - Not Found
- Mensagem: _"Não foi possível encontrar um endereço com esse id. Verifique e tente novamente."_

---

## Buscar por Id
**Tipo de Req.:** GET  
**Necessário:** Id do endereço a ser encontrado.

### Retornos

#### Endereço encontrado com sucesso.
Deve retornar um código de sucesso juntamente com as informações do Endereço.
- Código: 200 - OK
- Informações esperadas no retorno:
<pre>
   <code>
      {
         "padrao": true,
         "apelido": "apelido",
         "cep": "cep",
         "rua": "rua",
         "numero": "numero",
         "complemento": "complemento",
         "bairro": "bairro",
         "referencia": "referencia", 
         "cidade": "cidade",
         "estado": "estado"
         "nomePais": "nomePais"
      }
   </code>
</pre>

#### Id de endereço inexistente.
Deve retornar um código de erro e uma mensagem apropriada.
- Código: 404 - Not Found
- Mensagem: _"Não foi possível encontrar um endereço com esse id. Verifique e tente novamente."_

---

## Buscar Endereço por ID Usuário
**Tipo de Req.:** GET
**Necessário:** Id do usuário

### Retornos

#### Endereço encontrado com sucesso.
Deve retornar um código de sucesso juntamente com todos os endereços do usuário.
- Código: 200 - OK
- Informações esperadas no retorno:
<pre>
   <code>
        "enderecos": [
            {
                "padrao": true,
                "apelido": "apelido",
                "cep": "cep",
                "rua": "rua",
                "numero": "numero",
                "complemento": "complemento",
                "bairro": "bairro",
                "referencia": "referencia", 
                "cidade": "cidade",
                "estado": "estado",
                "nomePais": "nomePais"
            },
            {
                "padrao": false,
                "apelido": "apelido2",
                "cep": "cep2",
                "rua": "rua2",
                "numero": "numero2",
                "complemento": "complemento2",
                "bairro": "bairro2",
                "referencia2": "referencia2",
                "cidade": "cidade2",
                "estado": "estado2",
                "nomePais": "nomePais2"
            }

        ]
   </code>
</pre>

#### Nenhum endereço encontrado.
Deve retornar uma lista vazia e um código de sucesso.
- Código: 200 - OK
- Informações esperadas no retorno:
<pre>
   <code>
        "endereços": []
   </code>
</pre>

---