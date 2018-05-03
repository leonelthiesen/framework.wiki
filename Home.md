Bem vindo a documentação do framework web Micromed.

Um projeto criado com base neste framework geralmente terá 3 subprojetos: cliente do banco, back-end e front-end. O nome desses subprojetos terá o seguinte padrão:
*  projeto-dbclient para o cliente do banco; 
*  projeto-backend para o back-end;
*  projeto-frontend para o front-end.


Cliente do banco
---------------------------------
Usaremos o [Loopback](http://loopback.io/doc/en/lb3/) (versão 3) para tratar a comunicação com o(s) banco(s) de dado(s).

Como pode ser visto na sua documentação, ele possibilita o uso de vários bancos de dados como PostgreeSQL, MongoDB, Oracle, MySQL, SQL Server, entre outros.

Também é possível utilizar mais de 1 banco no mesmo projeto, possibilitando relacionamento entre entidades de bancos diferentes.

O motivo de usarmos o Loopback é a necessidade do framework de ser multibanco.

A comunicação das outras camadas com o cliente do banco será através de uma API REST disponibilizada pelo Loopback.

### SGBD padrão
O SGBD padrão para novos projetos com base neste framework será o PostgreeSQL.

Dependendo dos requisitos do projeto isto poderá ser alterado.

### Multi tenant
Caso exista a necessidade de um projeto ser *multi tenant* todas as entidades do banco de dados devem ter obrigatoriamente a propriedade *conta*, representando um *tenant*.

Back-end
---------------------------------
Será desenvolvido com [Typescript](https://www.typescriptlang.org/) e [Node.js](https://nodejs.org).

### Produtividade


Front-end
---------------------------------
Será desenvolvido com [Typescript](https://www.typescriptlang.org/) e [Angular](https://angular.io/).

### Produtividade
Utilizar o Angular-CLI para criar o projeto, componentes, serviços, entre outros.