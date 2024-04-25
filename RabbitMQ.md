## Shopping API - RabbitMQ
---

### Estória
> **Eu, como** Microserviço de Mensageria do Sistema de E-commerce,
> 
> **Devo** concender aos microserviços conexão de forma assincrona, consultar os serviços do Ecommerce e obter todos os dados no sistema.

---
## Configurando Ambiente
### Etapa1 - Gerar instancia do RabbitMQ – CloudAmqp
Acessar o site [www.cloudamqp.com](https://www.cloudamqp.com) e criar uma conta, a partir dessa conta instanciar o RabbitMQ com o nome e tag de escolha no plano Free, e cloud AWS.

---
### Etapa 2 - Gerar instancia do RabbitMQ – Docker
Para gerar uma instancia do RabbitMQ em um container é necessario ter acesso local a aplicação Docker, em seguida abrir o promp de comando como administrador na barra de pesquisa do windows pesquisando por CMD e clicando com o botão direito do mouse em “Abrir como administrador”.

No prompt ultilizar o comando:

``docker run -d -p 5672:5672 -p 15672:15672 --name rabbitmq rabbitmq:3.11-management``

O container com a instancia do RabbitMQ aparecerá na aplicação docker:  

Acessando a porta **15672** no browser via localhost, teremos a pagina de gerenciamento de filas:

_Obs: a senha e user padrão são_ **guest, guest,** _mas podem ser alteradas na aba_ **Admin**_._  


---
## Configurando Projeto
### Etapa 1: Configuração da API de Pedidos

A proposta de implementação da mensageria ficará centrada na **API de Pedidos**, pois é a API que consome e tem comunição com as demais API's como de usuario, produtos e desconto no fluxo necessario para gerar um pedido, portanto para usarmos o RabbitMQ no projeto, precisaremos da dependencia:

_Se utilizando Maven:_
<pre>
<code>
&lt;dependency&gt;
    &lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
    &lt;artifactId&gt;spring-boot-starter-amqp&lt;/artifactId&gt;
    &lt;version&gt;3.1.0&lt;/version&gt;
&lt;/dependency&gt;
</code>
</pre>

_Se utilizando Gradle:_

``implementation 'org.springframework.boot:spring-boot-starter-amqp:3.1.0'``

E no application.yml ou properties a conexão com a mensageria do modo a seguir:

<pre>
<code>
spring:
    rabbitmq:
        host: 
        localhost 
        port: 5672 
        username: guest 
        password: guest
</code>
</pre>  
Com isso o microserviço ja está com as configuraçoes basicas para usar a mensageria, o proximo passo é criar as exchanges, queus e routings para produzir as mensagens que serão entregues aos microserviços consumidores.

Sendo pelas exchanges, sempre que nós enviamos uma mensagem, as queus são as filas e routing as rotas no quais as exchanges devem encaminhar as mensagens da fila.

Primeiro devemos criar uma classe de configuração com o nome **ExchangeConfig**, exemplo abaixo:

_Obs: O tipo de exchange escolhido foi o direct exchange podendo ser alterada conforme preferencia_

<pre>
<code>
@Configuration 
public class ExchangeConfig {
    public static final String EXCHANGE_NAME = "shop-exchange"; //A EXCHANGE CRIADA FOI UMA DIRECT MAS
PODERIA SER UMA TOPIC POR EXEMPLO

@Bean 
DirectExchange exchange() {
    return new DirectExchange(EXCHANGE_NAME);
}
</code>
</pre>  

A seguir criaremos a Queue e a routing key, com uma classe nomeada como RabbitConfig:

<pre>
<code>
@RequiredArgsConstructor
@Configuration
public class RabbitConfig {
    private final DirectExchange directExchange;// INJETAR EXCHANGE CRIADA
    public static final String ROUTING_KEY_NAME = "pedido.nf.message"; // RO UTING KEY
    public static final String QUEUE_NAME = "pedido.nf.queue"; // FILA CRIADA

@Bean
Queue queue() {
    return QueueBuilder.durable(QUEUE_NAME).build(); // METODO PARA INSTANCIAR A FILA

@Bean
Binding binding() {
    return BindingBuilder.bind(queue()).to(directExchange).with(ROUTING_KEY_NAME);
//METODO PARA CONECTAR ROUTING KEY E EXCHANGE
 }
}
</code>
</pre>  

Proximo e ultimo passo, é criar um conversor para as mensagens para serem lidar em JSON:

_Obs: a implementação abaixo ultiliza um conversor global que pode ser alterado conforme
preferencia_

<pre>
<code>
@Configuration
public class ObjectMapperConfig {

@Bean
public Jackson2JsonMessageConverter jsonMessageConverter() {
    final Ob jectMapper mapper = new ObjectMapper();
    mapper.registerModule(new JavaTimeModule());
    return new Jackson2JsonMessageConverter(mapper);
    }
}
</code>
</pre>
---
### Etapa 2 : Criando o producer

Para gerarmos a mensagem que irá ser consumida precisar
criar um producer, um produtor de mensagens que irá transformar o pedido criado em uma mensagem.

Primeiro criamos a classe PedidoProducer:
<pre>
<code>
@Component
@RequiredArgsConstructor
public class PedidoProducer {
    private final RabbitTemplate template;
    public void sendMessage(Pedido pedidoDto) {
    template.convertAndSend(EXCHANGE_NAME, ROUTING_KEY_NAME, pedidoDto
    }
}
</code>
</pre>  

Proximo passo, é instanciar o producer no momento de criação do Pedido em uma service:

<pre>
<code>
@Service
public class PedidoService implements PedidoServiceInt {

@Autowired
PedidoProducer pedidoProducer;

//EXEMPLO METODO CRIAÇÃO DE PEDIDO
pedido.setPedidoDatails(detalhes);
pedido.setTotalPedido(totalPedido.floatValue());
pedido = pedidoRe pository.save(pedido);
pedidoProducer.sendMessage(pedido);
return pedido;
}
</code>
</pre>
---
### Etapa 3 : Criando o consumer
Para consumir a mensagem que será criada pelo producer a API precisá das seguintes configuraões:

_Se utilizando Maven:_
<pre>
<code>
&lt;dependency&gt;
    &lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
    &lt;artifactId&gt;spring-boot-starter-amqp&lt;/artifactId&gt;
    &lt;version&gt;3.1.0&lt;/version&gt;
&lt;/dependency&gt;
</code>
</pre>

_Se utilizando Gradle:_

``implementation 'org.springframework.boot:spring-boot-starter-amqp:3.1.0'``

No application.yml ou properties a conexão com a mensageria do modo a seguir:

<pre>
<code>
spring:
    rabbitmq:
        host: 
        localhost 
        port: 5672 
        username: guest 
        password: guest
</code>
</pre>  

O mapper deve conter as seguintes configurações:
<pre>
<code>
@Configuration
public class ObjectMapperConfig {

@Bean
public MessageConverter jsonMessageConverter() {
    final ObjectMapper mapper = new ObjectMapper();
    mapper.registerModule(new JavaTimeModule());
    return new Jackson2JsonMes sageConverter(mapper);
  }
}
</code>
</pre>  

No caso da API de Pedidos, o conteudo de retorno da mensagem é um pedido, então no serviço que irá consumir as mensagens é necessario haver a
entidade Pedido:

<pre>
<code>
@Entity
@Data
@NoArgsConstructor
@AllArgsConstructor
public clpublic class Pedido implements Serializable {

@Id
@GeneratedValue(strategy = GenerationType.AUTO) 
public int PedidoId;
}
</code>
</pre>  
E por ultimo iremos criar a classe Consumer para consumir as mensagens da Queue criada no
producer:
<pre>
<code>
@Slf4j
@Component
public class Consumer {
public static final String QUEUE_NAME = "pedido.nf.queue";

@RabbitListener (queues = QUEUE_NAME)
public void listener(Message message, Pedido pedidoDto) {
log.info("Mensagem recebida: {}", request);
    }
}
</code>
</pre>  

Com isso ao acessar o RabbitManager da instancia do rabbit ja vai ser possivel visualizar a fila com o
producer e o consumer e as mensagens sendo enviadas.  

---

### Manutenção

Em poucas palavras, RabbitMQ é um software open source de mensageria.

Fornece uma forma comunicação assíncrona de dados entre processos, aplicações ou servidores. É um dos brokers de
mensagens mais utilizados e implementa o protocolo AMQP Advanced Message Queueing Protocol.

A implementação acima é apenas uma base, sua implementação pode ser modificada. O rabbitmq dispoe de
modelos de exchanges diferentes como, **default**, **direct**, **fanout**, **topic** e **headers**, cada uma com uma
funcionalidade diferente podendo assim se adaptar melhor ao seu objetivo.