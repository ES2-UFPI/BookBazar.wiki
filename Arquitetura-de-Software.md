# Visão Geral

![image](https://github.com/ES2-UFPI/BookBazar/assets/146756486/b73124b3-7773-434d-9713-e330a0ee0b85)

O sistema BookBazar segue o padrão de arquitetura em camadas: apresentação, negócio e dados. Dessa forma, cada camada disponibiliza um conjunto de serviços, no qual fornece para a camada superior e cada nível não conhece os detalhes de implementação da outra camada.

Na camada de apresentação terá a interface do sistema, pelo qual o usuário poderá visualizar os anúncios dos livros, iniciar e acompanhar o processo de compra, consultar histórico de compra e venda e realizar o gerenciamento da conta do usuário. 

Na camada de negócio contém a lógica de negócios essenciais do sistema, definindo regras para como os dados dos anúncios dos livros são criados, armazenados, modificados e apresentados, gerenciamento do status de cada pedido realizado e gestão de regras de pagamentos.

Na camada de dados é onde os dados são armazenados e gerenciados. Ela fornece mecanismos para acessar e armazenar todas as informações relativas a livros, pedidos, clientes, transações e históricos de compras.

# Detalhamento dos Módulos
## Camada de Apresentação
A camada de apresentação possuirá duas telas de suma importância para o projeto tela principal e tela de visualização de anúncio. Não necessariamente todas as funcionalidades poderão ser visualizadas nas respectivas telas citadas da aplicação, mas a partir delas conseguiremos alcançar todas as funcionalidades descritas nos parágrafos a seguir.

Tela principal, contém a funcionalidade de visualização de perfil de usuário logado, consultar histórico de compra e venda de livros, realizar a listagem de livros com filtros, visualização de todos os anúncios disponíveis e será possível adicionar anúncio.

Tela de visualização de anúncio com seção de comentários e compra de produto com chat entre usuários, contém a funcionalidade de visualizar o anúncio em detalhes com seus respectivos comentários e com a possibilidade de compra o livro anunciado e realizar o início de chat entre usuários que participam da transação finalizada.

## Camada de Negócio
A camada de negócio fornece serviços para a camada de apresentação fazendo todas as validações e autenticação necessária dos dados, como: autenticação de usuário, transações entre usuários, anúncio de livros, ou seja, aplicando as regras de negócio e solicita o armazenamento na camada de dados.

## Camada de Dados
A camada de dados é responsável por armazenar todos os dados da aplicação do BookBazar, dados como: usuário, anúncio de livros, status de transações de compra de livros.

## Padrões de Projeto
Em um sistema de compra e venda de livros, o padrão Proxy é um padrão estrutural que permite controlar o acesso a um objeto, atuando como um intermediário entre o cliente e o objeto real. Por exemplo, o Proxy de autenticação pode ser usado para validar as credenciais do usuário antes de permitir o acesso aos recursos do sistema.

O padrão Observer será utilizado para implementar a funcionalidades para notificar a mudanças no status do pedido ou atualizações de estoque. Por exemplo, quando um livro foi vendido, o sistema pode notificar o usuário desta venda finalizada, ou seja, o observer reage a mudança sempre que a quantidade de um livro anunciado daquele usuário altera-se.

## Diagrama de Implementação
### Diagrama de Classe Geral

![classe](https://github.com/ES2-UFPI/BookBazar/assets/146756486/43eb4a9c-f951-43ad-8a00-048788f6a003)

# Diagrama de Implantação
![](https://github.com/ES2-UFPI/BookBazar/blob/main/WhatsApp%20Image%202024-04-24%20at%2022.19.29.jpeg)

O Cliente da aplicação mobile irá se comunicar por meio de requisições com o servidor (REST API) armazenado em nuvem, e o servidor estabelecerá uma conexão com o banco de dados, que também estará armazenado em nuvem, porém em uma instância separada, e isso permitirá a comunicação entre eles. Dessa forma, cada camada da aplicação pode ser alterada sem que isso afete diretamente as outras.

# Definição Tecnológica 
Serão utilizadas as seguintes tecnologias para implementação do projeto:
* Front-end: React Native
* Back-end: Django
* Banco de dados: MySQL

Além disso, será utilizado o Expo para execução do aplicativo front-end e a Amazon Web Services (AWS) para hospedagem do back-end e do banco de dados.