# Definição da Arquitetura

## Arquitetura Monolítica

> O frontend será construído com Angular, que é um framework front-end moderno e poderoso desenvolvido pela Google. Angular é adequado para criar interfaces de usuário interativas e responsivas.

> O backend será construído com Java e Spring Boot. Java é uma linguagem de programação amplamente usada e reconhecida por sua robustez, desempenho e escalabilidade. O Spring Boot é um framework Java que torna mais fácil e rápido desenvolver e implantar aplicativos Java.
 > - O Spring Boot fornecerá os seguintes recursos:
   > 1. Injeção de dependência
   > 2. Segurança
   > 3. Gerenciamento de transações
   > 4. Criação de APIs REST
   > 5. Banco de dados


> O MySQL será usado como banco de dados. O MySQL é um sistema de gerenciamento de banco de dados relacional popular e confiável. É adequado para armazenar informações estruturadas, como dados de cardápio, pedidos e informações do cliente.

> A comunicação entre os componentes será feita por meio de APIs REST e WebSockets.
  > - APIs REST serão usadas para a comunicação entre o frontend e o backend. As APIs REST são uma maneira eficiente e padronizada de comunicar 
      aplicativos.
  > - Os WebSockets serão usados para a comunicação bidirecional em tempo real entre o cliente e o servidor. Os WebSockets são uma excelente escolha para 
      notificações em tempo real, como alertas para garçons sobre pedidos prontos.

## Desenho da Arquitetura
 ### EXEMPLO
   
EX:

    Cliente
    |
    |
    |
    Angular
    |
    |
    |
    API REST
    |
    |
    |
    Backend
    |
    |
    |
    Spring Boot
    |
    |
    |
    MySQL

## Vantagens e Desvantagens
 - Vantagens
   > - Simplicidade: É uma arquitetura relativamente simples de implementar e manter.
   > - Escalabilidade: O aplicativo pode ser escalado horizontalmente adicionando mais instâncias do servidor.
   > - Reusabilidade: O código do aplicativo pode ser reutilizado em outros projetos.

 - Desvantagens
   > - Complexidade: A arquitetura monolítica pode se tornar complexa à medida que o aplicativo cresce.
   > - Manutenção: A manutenção do aplicativo pode ser desafiadora, pois todas as partes do aplicativo estão interconectadas.