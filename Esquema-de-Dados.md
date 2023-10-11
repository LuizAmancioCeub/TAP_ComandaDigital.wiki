> O esquema de banco de dados apresentado, é para um sistema de Cardápio e Comandas Digital em um restaurante ou estabelecimentos semelhantes. Ele contém várias tabelas que armazenam informações relacionadas a diferentes aspectos do funcionamento do restaurante, como garçons, mesas, pedidos, itens do cardápio, clientes, etc. 


#  Modelagem de Dados

![modelagem_dados](https://github.com/LuizAmancioCeub/TAP_ComandaDigital/assets/134547510/1a252e68-4d40-475d-8762-1fe542d1125f)

## Descrição das Tabelas e Relacionamentos

### 1. TB01_Perfil:
 - Armazena informações sobre os perfis de usuário. Cada perfil tem um número de perfil (NU_PERFIL) e um nome de perfil (PERFIL). Isso pode ser usado para categorizar os usuários, como garçons, gerentes, caixas, etc.

    #### 1.1. Relacionamento: 

     - 1 perfil para muitos usuários, o que significa que vários usuários podem ter o mesmo perfil.

***


### 2. TB05_Garcom: 
 - Armazena informações sobre os garçons, como número de garçom (NU_GARCOM), CPF, nome, telefone, matrícula e o número de perfil (NU_PERFIL) que faz 
   referência à tabela TB01_Perfil. Ela também possui uma relação com a tabela TB07_Mesa através da chave NU_GARCOM.

    #### 2.1. Relacionamento:
 
     - Entre a TB01_Perfil é de muitos garçons para 1 perfil. Isso significa que muitos garçons podem ter o mesmo perfil. A cardinalidade entre esta 
       tabela e a TB07_Mesa é de muitos garçons para 1 mesa, o que indica que um garçom pode ser responsável por muitas mesas.

***

### 3. TB13_Status: 
 - Essa tabela contém informações sobre os status que podem ser atribuídos a várias partes do sistema, como mesas, comandas, pedidos, itens, etc. Cada 
   status tem um número de status (NU_STATUS) e um nome de status (STATUS).

    #### 3.1. Relacionamento: 
    
     - A cardinalidade entre esta tabela e outras tabelas que fazem referência a status é de 1 para muitos. Isso significa que um status pode ser 
       atribuído a muitos registros em outras tabelas, como mesas, comandas, pedidos, itens, etc

***
		
### 4. TB07_Mesa: 
 - Armazena informações sobre as mesas do restaurante, incluindo um número de mesa (NU_MESA), um QR code para identificação, o número do garçom 
   responsável (NU_GARCOM) e o número do status (NU_STATUS). Possui relacionamentos com as tabelas TB05_Garcom e TB13_Status.

    #### 4.1. Relacionamento: 

     - A cardinalidade entre esta tabela e a TB05_Garcom é de 1 mesa para 1 garçom, indicando que cada mesa está associada a um único garçom. A 
       cardinalidade entre esta tabela e a TB13_Status é de 1 mesa para 1 status, o que significa que cada mesa tem um único status.

***

### 5. TB08_Comanda: 
 - Contém informações sobre as comandas abertas pelos clientes, incluindo um número de comanda (NU_COMANDA), o valor total da comanda (VALOR_TOTAL), o 
   número do status (NU_STATUS) e o número do Cliente(NU_CLIENTE) . O status pode indicar se a comanda está aberta, fechada, etc. Há uma relação com a 
   tabela TB13_Status.
    
    #### 5.1. Relacionamento: 

     - A cardinalidade entre esta tabela e a TB13_Status é de muitas comandas para 1 status, o que indica que várias comandas podem ter o mesmo status. A 
       cardinalidade entre esta tabela e a tabela TB06_Cliente é de 1 para 1, significando que cada cliente está associado a apenas uma comanda e cada 
       comanda associada a um cliente.

***

### 6. TB06_Cliente: 
 - Armazena informações sobre os clientes, incluindo número de cliente (NU_CLIENTE), CPF, nome, telefone, senha, número de mesa (NU_MESA), número de 
   perfil (NU_PERFIL) e número de comanda (NU_COMANDA). Essa tabela permite associar clientes a mesas, comandas e perfis.
    
    #### 6.1. Relacionamento: 

     - A cardinalidade entre esta tabela e a TB07_Mesa é de 1 cliente para N mesa, significando que cada cliente está associado a uma única mesa e cada 
       mesa poderá ser associada a vários clientes. A cardinalidade entre esta tabela e a TB01_Perfil é de muitos clientes para 1 perfil, indicando que 
       vários clientes podem ter o mesmo perfil.

***

### 7. TB12_Categoria: 
 - Essa tabela contém informações sobre categorias de itens do cardápio, como bebidas, sobremesas, etc. Cada categoria possui um número de categoria 
   (NU_CATEGORIA) e um nome de categoria (CATEGORIA).

    #### 7.1. Relacionamento: 

     - A cardinalidade entre esta tabela e a TB11_Item é de muitos itens para 1 categoria, o que significa que vários itens do cardápio podem pertencer à 
       mesma categoria.

***

### 8. TB11_Item: 
 - Armazena informações sobre os itens do cardápio, como número de item (NU_ITEM), nome, descrição, preço, imagem, número da categoria (NU_CATEGORIA) e 
   número do status (NU_STATUS). As chaves estrangeiras estão relacionadas com as tabelas TB12_Categoria e TB13_Status.

    #### 8.1. Relacionamento: 

     - A cardinalidade entre esta tabela e a TB12_Categoria é de 1 item para 1 categoria, indicando que cada item pertence a uma única categoria. A 
       cardinalidade entre esta tabela e a TB13_Status é de 1 item para 1 status, o que significa que cada item tem um único status.

***

### 9. TB04_Cozinha:
 - Contém informações sobre a cozinha do restaurante, incluindo um número de cozinha (NU_COZINHA), um tipo (como cozinha principal, cozinha de 
   sobremesas, etc.) e um número de perfil (NU_PERFIL) associado.

    #### 9.1. Relacionamento: 

     - A cardinalidade entre esta tabela e a TB01_Perfil é de muitas cozinhas para 1 perfil, indicando que várias cozinhas podem ter o mesmo perfil.

***

### 10. TB09_Pedido: 
 - Armazena informações sobre os pedidos feitos pelos clientes, incluindo número de pedido (NU_PEDIDO), valor, quantidade, número do status (NU_STATUS), 
   número da comanda (NU_COMANDA) e número da cozinha (NU_COZINHA). Possui relacionamentos com as tabelas TB13_Status, TB08_Comanda e TB04_Cozinha.

    #### 10.1. Relacionamento: 

     - A cardinalidade entre esta tabela e a TB13_Status é de muitos pedidos para 1 status, o que significa que vários pedidos podem ter o mesmo status. 
       A cardinalidade entre esta tabela e a TB08_Comanda é de muitos pedidos para 1 comanda, o que indica que vários pedidos podem estar associados a 
       uma única comanda. A cardinalidade entre esta tabela e a TB04_Cozinha é de muitos pedidos para 1 cozinha, o que significa que vários pedidos podem 
       ser preparados na mesma cozinha.

***

### 11. TB03_Caixa: 
 - Contém informações sobre os caixas do restaurante, incluindo número de caixa (NU_CAIXA), login, senha e número de perfil (NU_PERFIL). Há uma relação 
   com a tabela TB01_Perfil.

    #### 11.1. Relacionamento: 

     - A cardinalidade entre esta tabela e a TB01_Perfil é de muitos caixas para 1 perfil, o que indica que vários caixas podem ter o mesmo perfil.

***

### 12. TB02_Gerente: 
 - Armazena informações sobre os gerentes do restaurante, incluindo número de gerente (NU_GERENTE), nome, CPF, senha, matrícula e número de perfil 
   (NU_PERFIL). Também possui uma relação com a tabela TB01_Perfil.

    #### 12.1. Relacionamento: 

     - A cardinalidade entre esta tabela e a TB01_Perfil é de muitos gerentes para 1 perfil, indicando que vários gerentes podem ter o mesmo perfil.

***

### 13. TB14_FeedBack:
 - Contém informações sobre o feedback dado pelos clientes, incluindo número de feedback (NU_FEEDBACK), avaliação, comentário, número do cliente 
   (NU_CLIENTE) e número do item (NU_ITEM). Possui relacionamentos com as tabelas TB06_Cliente e TB11_Item.

    #### 13.1. Relacionamento: 

     - A cardinalidade entre esta tabela e a TB06_Cliente é de muitos feedbacks para 1 cliente, o que significa que um cliente pode fornecer vários 
       feedbacks. A cardinalidade entre esta tabela e a TB11_Item é de muitos feedbacks para 1 item, indicando que um item pode receber vários feedbacks.

### 14. TB10_Pedido_Item: 
- É uma tabela de associação que relaciona pedidos a itens. Cada registro contém o número do pedido (NU_PEDIDO) e o número do item (NU_ITEM), formando 
  uma relação muitos-para-muitos entre pedidos e itens.

   #### 14.1. Relacionamento: 

    - Esta tabela representa uma relação muitos-para-muitos entre pedidos e itens. A cardinalidade entre esta tabela e a TB09_Pedido é de muitos pedidos 
      para muitos itens, o que significa que um pedido pode conter vários itens e um item pode estar em vários pedidos.


