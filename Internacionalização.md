## Ferramenta:
O framework utilizara as ferramentas do angular i18n para que possa trabalhar com vários idiomas;

## Implementação:
Para implementar o Angular i18n no projeto é necessário criar uma pasta chamada locale dentro da pasta src do projeto que será criado, dentro dessa pasta devem ser criados três arquivos:
* `messages.pt-BR.xlf`
* `messages.es.xlf`
* `messages.en-US.xlf`

Deve-se também alterar o arquivo `angular.json` da seguinte forma:

* Dentro do do objeto `build`, procure pelo objeto `configurations`;
* Dentro do objeto `configurations` crie os objetos: `production-pt-BR`, `production-en-US` e `production-es`;
* A estrutura desses novos objetos criados para cada idioma deve ser a seguinte:
`              "fileReplacements": [{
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
              "i18nMissingTranslation": "error"`
