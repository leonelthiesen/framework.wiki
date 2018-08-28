## Ferramenta:
O framework utilizara as ferramentas do angular i18n para que possa trabalhar com vários idiomas;

## Implementação:
Para implementar o Angular i18n no projeto é necessário criar uma pasta chamada locale dentro da pasta src do projeto que será criado, dentro dessa pasta devem ser criados três arquivos:
* `messages.pt-BR.xlf`
* `messages.es.xlf`
* `messages.en-US.xlf`

Deve-se também alterar o arquivo `angular.json` da seguinte forma:

`{`
`  ...`
`      "architect": {`
`        "build": {`
`          ...`
`          "configurations": {`
`            "production-pt-BR": {`
`              "fileReplacements": [`
`                {`
`                  "replace": "src/environments/environment.ts",`
`                  "with": "src/environments/environment.prod.ts"`
`                }`
`              ],`
`              "optimization": true,`
`              "outputHashing": "all",`
`              "sourceMap": false,`
`              "extractCss": true,`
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
              "fileReplacements": [
                {
                  "replace": "src/environments/environment.ts",
                  "with": "src/environments/environment.prod.ts"
                }
              ],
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
              "fileReplacements": [
                {
                  "replace": "src/environments/environment.ts",
                  "with": "src/environments/environment.prod.ts"
                }
              ],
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
    },
    ...
}
