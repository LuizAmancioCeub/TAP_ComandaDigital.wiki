# Descrição do BackEnd

 As linguagens de programação backend lidam com os bastidores das funcionalidades das aplicações web. É o código que conecta a internet com o banco de dados, gerencia as conexões dos usuários e alimenta a aplicação web. O backend trabalha em conjunto com o frontend para entregar o produto para o usuário final.

## Diagrama de Classes

![Diagrama Classe Comanda_Digital](https://github.com/LuizAmancioCeub/TAP_ComandaDigital/assets/134547510/f6131800-f7f7-452f-8b47-d23577073e1c)

## Spring
  - Para gerar o projeto Spring foi usado o [Spring Initializr](https://start.spring.io/)
   
   ![SpringDependecies](https://github.com/LuizAmancioCeub/TAP_ComandaDigital/assets/134547510/c9201729-311f-40de-b459-24c99be3110e)

  
  ### - Dependências
  
  #### 1. Spring Web: 
                   O Spring WEB é um framework que nos auxilia no desenvolvimento de aplicações web. Com ele, nós conseguimos ter facilidade e 
                   flexibilidade para trabalhar com requisições web. Utiliza o padrão MVC(Model-View-Controller) que sugere uma maneira para você 
                   pensar na divisão de responsabilidades, principalmente dentro de um software web, dividindo as camadas em model, view, controller. 
                   Com ele podemos separar o código relativo à interface do usuário das regras de negócio. 

                   Ele já possui as principais funcionalidades que precisamos para o desenvolvimento: atender as requisições HTTP, delegar 
                   responsabilidades de processamento de dados para outros componentes e preparar as respostas HTTP.


  #### 2. Spring Data JPA:
                   Este projeto facilita a criação de repositórios, sendo responsável por sua implementação, ou seja, da camada de persistência de 
                   dados, oferecendo funcionalidades para o acesso ao banco de dados.

                   Basicamente, ele adiciona uma camada extra sobre o JPA Provider, onde este módulo contém uma camada chamada Repositórios 
                   (JpaRepository). Essa camada dá suporte à criação de repositórios estendendo as interfaces do Spring Data.   

  #### 3. Spring Security:
                   Framework do projeto Spring que possui um sistema de autenticação e autorização de alto nível e altamente customizável para aplicações 
                   Java.
                   O framework inclusive é a solução oficial para implementação de recursos de segurança em aplicações Spring Boot, porém ele também pode 
                   ser utilizado em conjunto com outros frameworks.
                   
                   - Autenticação : É o login da aplicação. Trata-se da etapa de verificação se um determinado usuário possui credenciais válidas para 
                                    acessar a nossa aplicação. 

                   - Autorização: É o processo que acontece depois da autenticação. É o momento onde a aplicação verifica se o usuário atualmente 
                                  autenticado tem permissão de acesso a um determinado recurso.

 #### 4. Spring Hateoas:
                 Spring-HATEOAS é uma biblioteca de APIs que podemos usar para criar representações REST que seguem o padrão HATEOAS.

                 HATEOAS ou (Hypertext as the Engine of Application State) é um modelo que permite que você navegue entre seus endpoints de forma 
                 dinâmica através de links e URLs e sem precisar do conhecimento prévio sobre a API. Nesse caso o cliente descobrirá as URLs conforme 
                 navega entre seus recursos.

  #### 5. Validation:
                 Especificação [Java](https://blog.engdb.com.br/java-vs-kotlin/) que tem a finalidade de lidar com as validações de dados de um modo 
                 centralizado, tendo em vista que elas são integradas ao código a partir de anotações. Com isso, você torna as informações muito mais 
                 consistentes em várias camadas, o que melhora a eficiência das respostas em requisições que têm algum problema.  
                 
  #### 6. MySQL Driver:
                   Driver do SGDB SQL que irá ser utilizado.

  #### 7. Lombock:
                   O projeto Lombok é uma biblioteca Java que visa a diminuição de código boilerplate e aumento da produtividade no desenvolvimento, 
                   ela consegue fazer isso “plugando” código no momento de build do projeto.

                   Dessa maneira você como pessoa que esta desenvolvendo o projeto não terá mais que ficar escrevendo mêtodos getters e setters, basta 
                   apenas adicionar as anotações do Lombok em sua classe que no momento do build o Lombok irá gerar o código necessário e então inclui- 
                   lo no arquivo .class gerado.

 #### 8. Spring Boot Dev Tools:
                  Spring Boot Devtools é um conjunto de funcionalidades que auxilia no desenvolvimento da aplicação. Como, por exemplo, restart 
                  automático da aplicação quando ocorre alguma mudança no código.
                  
                  Obs:  A dependência Spring Boot Dev Tools ela é útil somente para o desenvolvimento do projeto.

 ### - Arquitetura do Projeto Spring
  ![181ab324-d8b6-47b9-99e3-36f061a0b3bf](https://github.com/LuizAmancioCeub/TAP_ComandaDigital/assets/134547510/21d86159-d605-4517-85ac-c65114192312)

Models:
Este pacote contém as classes que representam entidades de negócios ou objetos de dados. São mapeadas para tabelas em um banco de dados relacional.

Controllers:
Este pacote contém as classes responsáveis por receber as requisições HTTP, interagir com os objetos de serviço e fornecer as respostas adequadas. Controllers lidam com a entrada e a saída da aplicação.

Services:
Este pacote contém as classes de serviço. Essas classes contêm a lógica de negócios da aplicação. Elas são chamadas pelos controllers para realizar operações específicas e podem orquestrar chamadas a vários repositórios.

Repositories:
Este pacote contém as interfaces ou classes que fornecem métodos para acessar o banco de dados. Eles encapsulam a lógica de acesso a dados e fornecem uma camada de abstração sobre o sistema de armazenamento de dados.

Dtos (Data Transfer Objects):
Este pacote contém classes que representam objetos usados para transferir dados entre camadas ou módulos da sua aplicação. Eles são usados para modelar a entrada e saída das operações do controller.

Infra.Security:
Responsável por lidar com questões relacionadas à segurança, autenticação e autorização. Ele é crucial para proteger os recursos da aplicação, garantindo que apenas usuários autenticados e autorizados possam acessar determinadas funcionalidades.
 
![image](https://github.com/LuizAmancioCeub/TAP_ComandaDigital/assets/134547510/c20e34f3-ff32-47cd-88e2-7e0059ac252c)


 > AuthService: Classe que implementa a interface UserDetailsService do Spring Security. Essa classe é responsável por carregar detalhes 
   do usuário durante o processo de autenticação, como buscar informações do usuário no banco de dados.

 > SecurityConfig: Classe de configuração onde são definidas as configurações de segurança para a aplicação. Configurações como quem 
   pode acessar determinados endpoints, configurações de sessão, entre outras.

 > SecurityFilter: Filtro que é executado em cada requisição HTTP para aplicar lógica de segurança. Usado para validar tokens, configurar o 
   contexto de segurança e realizar outras tarefas relacionadas à segurança.

 > TokenService: Classe responsável por gerar e validar tokens de autenticação, utilizados em cenários de autenticação stateless, como o 
   uso de JWT (JSON Web Tokens).