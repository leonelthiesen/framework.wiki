Bem vindo a documentação do framework web Micromed.

Um projeto criado com base neste framework geralmente terá 3 subprojetos: cliente do banco, back-end e front-end.

O nome desses subprojetos terá o seguinte padrão:
*  projeto-dbclient para o cliente do banco. 
*  projeto-backend para o back-end.
*  projeto-frontend para o front-end.


Cliente do banco
---------------------------------
Utiliza o [Loopback](http://loopback.io/doc/en/lb3/) (versão 3) para tratar a comunicação com o(s) SGBD(s).

Como pode ser visto na sua documentação, ele possibilita o uso de vários bancos de dados como PostgreeSQL, MongoDB, Oracle, MySQL, SQL Server, entre outros.

É possível utilizar mais de 1 banco no mesmo projeto, possibilitando relacionamento entre entidades de bancos diferentes.

O motivo de usarmos o Loopback é a necessidade do framework de ser multibanco.

A comunicação do back-end com o cliente do banco será através de APIs REST disponibilizadas pelo Loopback.

### SGBD padrão
O SGBD padrão para novos projetos com base neste framework será o PostgreeSQL.

Dependendo dos requisitos do projeto isto poderá ser alterado.

### Multi tenant
Caso exista a necessidade de um projeto ser *multi tenant* todas as entidades do banco de dados devem ter obrigatoriamente a propriedade *conta*, representando um *tenant*.

### Produtividade
Utilizar as ferramentas do loopback para criar o projeto, os modelos, os relacionamentos entre os modelos e as fontes de dados: https://loopback.io/doc/en/lb3/Command-line-tools.html

Back-end
---------------------------------
Será desenvolvido com [Typescript](https://www.typescriptlang.org/) e [Node.js](https://nodejs.org).

### Produtividade
Utilizar o gerador do próprio framework para criar os arquivos referentes ao CRUD de um entidade.

### Padronização
Utilizar o TSLINT no projeto. Se disponível utilizar um plugin para validar o código usando TSLINT em momento de edição.
Para o VSCode existe o plugin chamado eg2.tslint.

### Serviços
- [Relatórios](Renderizador-de-Relatórios) : a partir de um ponto de acesso do backend, o serviço recebe um objeto de configuração e um objeto de consulta de dados para geração do relatório pré-formatado.

Front-end
---------------------------------
Será desenvolvido com [Typescript](https://www.typescriptlang.org/) e [Angular](https://angular.io/).
Para componentes visuais será utilizado o [PrimeNg](https://www.primefaces.org/primeng) com o tema [Paradise](https://www.primefaces.org/paradise-ng).

### Produtividade
Utilizar o Angular-CLI para criar o projeto, componentes, serviços, entre outros.

### Padronização
Utilizar o TSLINT no projeto. Se disponível utilizar um plugin para validar o código usando TSLINT em momento de edição.
Para o VSCode existe o plugin chamado [eg2.tslint](https://marketplace.visualstudio.com/items?itemName=eg2.tslint).
Seguir o [style guide do Angular](https://angular.io/guide/styleguide).