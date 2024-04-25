# Visão Geral
--conteúdo--
# Detalhamento dos Módulos
--conteúdo--
# Diagrama de Implantação
![](https://github.com/ES2-UFPI/BookBazar/blob/main/WhatsApp%20Image%202024-04-24%20at%2022.19.29.jpeg)

O Cliente da aplicação mobile irá se comunicar por meio de requisições com o servidor (REST API) armazenado em nuvem, e o servidor estabelecerá uma conexão com o banco de dados, que também estará armazenado em nuvem, porém em uma instância separada, e isso permitirá a comunicação entre eles. Dessa forma, cada camada da aplicação pode ser alterada sem que isso afete diretamente as outras.  
# Definição Tecnológica 
Serão utilizadas as seguintes tecnologias para implementação do projeto:
* Front-end: React Native
* Back-end: Django
* Banco de dados: MySQL

Além disso, será utilizado o Expo para execução do aplicativo front-end e a Amazon Web Services (AWS) para hospedagem do back-end e do banco de dados.