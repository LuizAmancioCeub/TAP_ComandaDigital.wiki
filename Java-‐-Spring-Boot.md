# Descrição do BackEnd

 As linguagens de programação backend lidam com os bastidores das funcionalidades das aplicações web. É o código que conecta a internet com o banco de dados, gerencia as conexões dos usuários e alimenta a aplicação web. O backend trabalha em conjunto com o frontend para entregar o produto para o usuário final. As linguagens do BackEnd são: Python, Java, JavaScript e Ruby.

## Diagrama de Classes

![Diagrama Classe Comanda_Digital](https://github.com/LuizAmancioCeub/TAP_ComandaDigital/assets/134547510/f6131800-f7f7-452f-8b47-d23577073e1c)

## Spring
  - Para gerar o projeto Spring foi usado o [Spring Initializr](https://start.spring.io/)
   ![image](https://github.com/LuizAmancioCeub/TAP_ComandaDigital/assets/134547510/c97e7d89-a60b-40f9-9169-4fe68f628642)
  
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

  #### 3. MySQL Driver:
                     Driver do SGDB SQL que irá ser utilizado.

  #### 4. Lombock:
                     O projeto Lombok é uma biblioteca Java que visa a diminuição de código boilerplate e aumento da produtividade no desenvolvimento, 
                     ela consegue fazer isso “plugando” código no momento de build do projeto.

                     Dessa maneira você como pessoa que esta desenvolvendo o projeto não terá mais que ficar escrevendo mêtodos getters e setters, basta 
                     apenas adicionar as anotações do Lombok em sua classe que no momento do build o Lombok irá gerar o código necessário e então inclui- 
                     lo no arquivo .class gerado.