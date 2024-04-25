## Shopping API - Spring Cloud

---

### Estória
> Eu, como Micro Serviço de Service Discovery e Registry do Sistema de E-commerce.
>
> Quero consultar os serviços do Ecommerce e obter todos os dados no sistema .

---

### Etapa 1: Service Registry e Service Discovery - Eureka
Devo conter uma aplicação que seja o Service Discovery – Server, e ao mesmo tempo ser descoberto por esse serviço. Além disso os serviços a serem descobertos precisam ser reconhecidos como clients e apresentar os mesmos visualmente em uma dashboard.

Para executar a função acima precisarei das dependências:  
``implementation 'org.springframework.cloud:spring-cloud-starter-netflix-eureka-client'``  
``implementation 'org.springframework.cloud:spring-cloud-starter-netflix-eureka-server'``

E na classe Main conter habilitado as anotações:  
``@EnableEurekaServer``  
``@EnableDiscoveryClient``


Por fim conter os parametros de configuração de server em properties ou yml que contenha a seguinte implementação, 
após a implementação do server a dashboard ficará disponivel no localhost com a porta definida na configuração, 
sendo necessario configurar nas APIS que serão descobertas pelo Eureka Server a anotação ``@EnableDiscoveryClient`` 
e apontar o eureka server no properties ou YML.

#### CONFIG EUREKA SERVER
<pre>
<code>
eureka:
    client:
        registerWithEureka: true
        fetchRegistry: false
        serviceUrl:
            defaultZone: http://${EUREKA_SERVICE_NAME:localhost}:8761/eureka
    instance:
        prefer-ip-address: true
</code>
</pre>

---

### Etapa 2: Conexão HTTP entre Microsserviços – Feign
Devo conectar os Microsserviços de Usuario e Produtos, atraves de requisiçoes HTTP, retornando via URLs as requests em JSON.

Para isso necessária a dependência:  
``implementation 'org.springframework.cloud:spring-cloud-starter-openfeign:4.0.1'``

Deve conter na classe Main a anotação: ``@EnableFeignClients``, tanto na aplicação que será o server, quanto no client. Será necessário criar uma interface Consumer e sua implementação no service.

#### EXEMPLO: INTERFACE CONSUMER
<pre>
<code>
@Component
@FeignClient(name = "user-service", url = "http://localhost:9005", path = "/users")
public interface UserConsumer {
    @GetMapping(value = "/user", produces="application/json", consumes="application/json")
    @ResponseStatus(code = HttpStatus.OK)
    public List&lt;UserDto&gt; list();
}
</code>
</pre>

#### EXEMPLO: IMPLEMENTAÇÃO NO SERVICE
<pre>
<code>
@Autowired
UserConsumer userConsumer;

public UserDto getUsers() {
    List&lt;UserDto&gt; user1 = userConsumer.list();
    return new UserDto();
}
</code>
</pre>

---

### Etapa 3: Circuit Breaker - Resilience4J
Devo conter um modo de executar um circuit breaker, caso algum Microsserviço do sistema de Ecommerce esteja indisponivel ou seus endpoints que consumam outras APIs que dependam do Feign, apontar a mensagem: ``“URL indisponivel no momento, tente novamente”``  
O Resilience4J funciona em estados, entra em estado aberto quando uma certa quantidade de requisições falham e assim o método ou recurso externo não pode mais ser chamado. É interessante sabermos um pouco sobre seu funcionamento para utilizarmos suas configurações.

Dependência:  
``implementation 'io.github.resilience4j:resilience4j-spring-boot3:2.0.2'``  
``implementation 'o.github.resilience4j:resilience4j-circuitbreaker:2.0.2'``  
``implementation 'org.springframework.boot:spring-boot-starter-aop:3.0.4'``


#### EXEMPLO: IMPLEMENTAÇÃO NA CONTROLLER
<pre>
<code>
@RestController 
@RequestMapping("/") 
@Slf4j 
public class PedidoController { 
 
    @Autowired 
    PedidoService pedidoService; 
 
    @CircuitBreaker(name = "list", fallbackMethod = "returnUserDataFallback") 
    @GetMapping(value = "/pedidos") 
    @ResponseStatus(code = HttpStatus.OK) 
    public List<PedidoDto> list() { 
        return pedidoService.findall(); 
    }

    public ResponseEntity<?> returnUserDataFallback(Long id, Exception e) { 
        log.debug(MessageFormat.format("Erro ao tentar acessar a API de usuario: id :{0} {1}", id, e)); 
        return ResponseEntity.ok("Usuario não encontrado, tente novamente"); 
    }
}
</code>
</pre>

O Resilience4J precisa que seus metodos tenham suas propriedades configuradas em uma file.yml ou properties como abaixo:
<pre>
<code>
resilience4j: 
  circuitbreaker: 
    instances: 
      list: -> NOME DO FALLBACK METHOD 
          # Define se o CircuitBreaker deve ser registrado como um indicador de saúde 
          registerHealthIndicator: true 
          # Define o tamanho da janela deslizante do CircuitBreaker 
          slidingWindowSize: 10 
          # Define o tipo de janela deslizante que será usada para contar o número de chamadas 
 
          slidingWindowType: COUNT_BASED 
          # Define o número máximo de chamadas permitidas em estado meio aberto 
          permittedNumberOfCallsInHalfOpenState: 4 
          # Define o número mínimo de chamadas necessárias antes de considerar o estado do CircuitBreaker 
          minimumNumberOfCalls: 10 
          # Define a duração de espera em estado aberto antes de tentar reabrir 
          waitDurationInOpenState: 5s 
          # Define o limiar de taxa de chamadas lentas 
          slowCallRateThreshold: 50 
          # Define a duração da chamada lenta em segundos 
          slowCallDurationThreshold: 5s 
          # Define o limiar de taxa de falhas 
          failureRateThreshold: 5
</code>
</pre>
---

### Etapa 4: Spring Cloud Gateway
Devo  conter  uma  aplicação  Gateway  que  contenham  possa  ser  acessada  pela  aplicação  Client (FronEnd),  que  contenha  o  roteamento  dos  Microsserviços  e  chamadas  sincronas utilizando  o  nome dos mesmos.

Dependência:
<pre>
<code>
&lt;dependency&gt; 
    &lt;groupId&gt;org.springframework.boot&lt;/groupId&gt; 
    &lt;artifactId&gt;spring-boot-actuator&lt;/artifactId&gt; 
&lt;/dependency&gt; 
&lt;dependency&gt; 
    &lt;groupId&gt;org.springframework.boot&lt;/groupId&gt; 
    &lt;artifactId&gt;spring-boot-starter-webflux&lt;/artifactId&gt; 
&lt;/dependency&gt; 
&lt;dependency&gt; 
    &lt;groupId&gt;org.springframework.cloud&lt;/groupId&gt; 
    &lt;artifactId&gt;spring-cloud-starter-gateway&lt;/artifactId&gt; 
&lt;/dependency&gt; 
</code>
</pre>

Para configurarmos as rotas podemos usar uma file.yml como o exemplo abaixo:
<pre>
<code>
spring: 
  cloud: 
    gateway: 
      routes: 
      - id: user-service 
        uri: http://localhost:8080 
        predicates: 
        - Path=/user 
management: 
  endpoints: 
    web: 
      exposure: 
        include: "*' 
</code>
</pre>

E configurar para acessar as três  APIS DO ECOMMERCE.

---

### Manutenção
> Eu como operador (Integração) do Sistema de E-commerce. Devo seguir a arquitetura abaixo, ou semelhante.
