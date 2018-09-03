Devido as necessidades de estar preparado para que os sistemas criados com o framework possam ser rodados com vários idiomas, por padrão vamos utilizar os idiomas Português-BR, Inglês-USA e Espanhol;

## Ferramenta:
O framework utilizara as ferramentas do angular i18n para que possa trabalhar com vários idiomas;

## Implementação:
Para implementar o Angular i18n no projeto é necessário criar uma pasta chamada `locale` dentro da pasta `src` do projeto que será criado, dentro dessa pasta devem ser criados três arquivos:
* `messages.pt-BR.xlf`
* `messages.es.xlf`
* `messages.en-US.xlf`

Deve-se também alterar o arquivo `angular.json` da seguinte forma:
```
{
  ...
  "architect": {
  "build": {
      ...
      "configurations": {
          "production-pt-BR": {
              "fileReplacements": [{
                  "replace": "src/environments/environment.ts",
                  "with": "src/environments/environment.prod.ts"
              }],
              "optimization": true,
              "outputHashing": "all",
              "sourceMap": false,
              "extractCss": true,
              "namedChunks": false,
              "aot": true,
              "extractLicenses": true,
              "vendorChunk": false,
              "buildOptimizer": true,
              "outputPath": "dist/my-project-pt-BR/",
              "i18nFile": "src/locale/messages.pt-BR.xlf",
              "i18nFormat": "xlf",
              "i18nLocale": "pt-BR",
              "i18nMissingTranslation": "error"
          },
          "production-en-US": {
              "fileReplacements": [{
                  "replace": "src/environments/environment.ts",
                  "with": "src/environments/environment.prod.ts"
              }],
              "optimization": true,
              "outputHashing": "all",
              "sourceMap": false,
              "extractCss": true,
              "namedChunks": false,
              "aot": true,
              "extractLicenses": true,
              "vendorChunk": false,
              "buildOptimizer": true,
              "outputPath": "dist/my-project-en-US/",
              "i18nFile": "src/locale/messages.en-US.xlf",
              "i18nFormat": "xlf",
              "i18nLocale": "en-US",
              "i18nMissingTranslation": "error"
          },
          "production-es": {
              "fileReplacements": [{
                  "replace": "src/environments/environment.ts",
                  "with": "src/environments/environment.prod.ts"
              }],
              "optimization": true,
              "outputHashing": "all",
              "sourceMap": false,
              "extractCss": true,
              "namedChunks": false,
              "aot": true,
              "extractLicenses": true,
              "vendorChunk": false,
              "buildOptimizer": true,
              "outputPath": "dist/my-project-es/",
              "i18nFile": "src/locale/messages.es.xlf",
              "i18nFormat": "xlf",
              "i18nLocale": "es",
              "i18nMissingTranslation": "error"
          },
          "pt-BR": {
              "aot": true,
              "outputPath": "dist/my-project-pt-BR/",
              "i18nFile": "src/locale/messages.pt-BR.xlf",
              "i18nFormat": "xlf",
              "i18nLocale": "pt-BR",
              "i18nMissingTranslation": "error"
          },
          "en-US": {
              "aot": true,
              "outputPath": "dist/my-project-en-US/",
              "i18nFile": "src/locale/messages.en-US.xlf",
              "i18nFormat": "xlf",
              "i18nLocale": "en-US",
              "i18nMissingTranslation": "error"
          },
          "es": {
              "aot": true,
              "outputPath": "dist/my-project-es/",
              "i18nFile": "src/locale/messages.es.xlf",
              "i18nFormat": "xlf",
              "i18nLocale": "es",
              "i18nMissingTranslation": "error"
          },
          "production": {
              ...
          }
      }
  },
  "serve": {
      ...
      "configurations": {
          "pt-BR": {
              "browserTarget": "translations-prj:build:pt-BR"
          },
          "en-US": {
              "browserTarget": "translations-prj:build:en-US"
          },
          "es": {
              "browserTarget": "translations-prj:build:es"
          },
          ...
      }
  },
  ...
  },
  "lint": {
      ...
  }
}
```

Com as alterações acima incluídas dentro dos objetos `build` > `configurations` e `serve` > `configurations` já será possível rodar o sistema ou rodar um build utilizando o `--configuration=` informando a sigla do idioma após o `ng serve` ou após o `ng build`: `ng serve --configuration=pt-BR` ou `ng build --prod --configuration=en-US`;

## Utilizando o i18n:

Para utilizar o i18n é bem simples, precisamos apenas inseri-lo dentro da tag html que contém o texto ao qual nós gostaríamos de traduzir, exemplo: `<h1 i18n>Hello World</h1>`, dessa  forma o sistema já irá entender que o texto contido dentro da tag h1 irá ser traduzido;

Porém para melhorar o desenvolvimento o i18n pode receber alguns parâmetros que podem facilitar a vida dos desenvolvedores e até mesmo de quem irá traduzir os textos para os três idiomas; Os parâmetros que o i18n recebe são: `maning`, `description` e `id`;

### Maning: 
Para informar o maning é necessário colocá-lo da seguinte forma no html: `<h1 i18n="page title|">Hello World</h1>`; Após o i18n é passado o `=` e aberto aspas duplas, o maning nada mais é do que o significado literal daquele texto, ele deve ser descrito de forma curta e descrevendo o que significa aquele texto contido dentro da tela ou do que ele se trata; O maning também deve ser sempre acompanhado do caracter `|` no final, sem esse carácter ao final, o sistema do i18n não o interpretará como maning e sim como description;

### Description: 
Para informar o description é necessário colocá-lo da seguinte forma no html: `<h1 i18n="The title for our i18n sample">Hello World</h1>`; Como podemos ver o description é uma simples string que descreve o texto contido dentro da tag em questão, ele funciona da mesma forma que o maning, porém não é informado o `|` ao seu final; O description deve ser descrito de forma clara e objetiva sem informar muito texto para não encher a tag de conteúdo;

### ID: 
Para informar o ID é necessário colocá-lo da seguinte forma no html: `<h1 i18n="@@helloWorldID">Hello World</h1>`; Como podemos observar o id deve ser informado sempre após `@@` para que o i18n entenda que aquilo se trata do id do texto dentro da tag; Para uma explicação mais direta, todo elemento html que usa o i18n contém um ID, ele é criado automaticamente quando só usamos `<h1 i18n>Hello World</h1>`, porém dessa forma toda e qualquer alteração dentro do hello world, mesmo que seja um espaço em branco irá alterar seu id e com isso será necessário refazer a tradução daquele elemento; Além disso quando informamos o ID podemos aproveita-lo em outros elementos html sem precisar fazer uma nova tradução, apenas utilizando a antiga: Exemplo: `<p i18n="@@helloWorldID">Hello World Again</p>`; No exemplo anterior o Hello World Again irá usar a mesma tradução do Hello World independente de qual texto estará dentro da tag html;

### Padrões de desenvolvimento:
Como padrão de desenvolvimento dos sistemas utilizando o framework iremos usar os três parâmetros sempre da seguinte forma: `<h1 i18n="site title|The title for our i18n sample app@@appTitle">Angular Internalization</h1>`; Ou seja maning|description@@ID, como é possível observar não existem espaços entre uma propriedade e outra, o motivo disso é que após o `|` ou `@@` o i18n entende que a propriedade anterior foi encerrada, por isso não podem existir espaços em branco entre uma propriedade e outra;

Como isso cada programador irá fazer suas atividades e quando for criar ou alterar uma página HTML deve sempre seguir o padrão de desenvolvimento descrito acima nos elementos HTML; Observação: Sempre que for criar um novo elemento HTML com algum texto contido dentro do mesmo será necessário verificar se o texto que você vai inserir já não existe dentro de algum lugar do sistema para que possa usar o mesmo ID no i18n;

Ao concluir o desenvolvimento de suas atividades cada programador deve ir ao console onde está rodando sua aplicação front end e executar o seguinte comando: `ng xi18n`; Esse comando serve para gerar ou atualizar arquivo `messages.xlf` que irá sempre estar dentro da pasta src de cada projeto no front end; Esse arquivo contém todos os elementos de todas as páginas html que possuem o i18n, portanto ele nunca deve ser modificado manualmente e muito menos apagado; Esse arquivo deve sempre ser atualizado somente com o comando `ng xi18n` e commitado junto as alterações para que ao final quando for lançado a versão possam ser criados as traduções de cada idioma em seus respectivos arquivos com base no arquivo `messages.xlf`.

### Documentação:
Para mais informações de funcionamento ou dúvidas sobre utilização do Angular i18n podem acessar a [Documentação do Angular i18n](https://angular.io/guide/i18n)