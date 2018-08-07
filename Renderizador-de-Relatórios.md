# Renderizador de Relatórios

O serviço expõe ponto de acesso da api (```POST /relatorio```) do _backend_ e tem como funcionalidade a renderização de  relatórios com base no objeto de configurações fornecido através do corpo do _request_.

## Objeto de configuração

O objeto de configuração define a forma como o relatório será apresentado. Possui duas propriedades principais: ```metaData``` e ```query```.
- [```metaData```](#metaData) : Define como os dados serão apresentados.
- ```query``` : Define quais dados serão apresentados. O formato do objeto aceito é compatível com o objeto [query](https://loopback.io/doc/en/lb3/Querying-data.html) da API Node do Loopback.

### metaData

```metaData``` contém as seguintes propriedades:
- [```header-information```](#header-information) (objeto): _objeto_ que define informações gerais do relatório;
- ```headers``` (array<[header](#header)>) : _array_ que define quais colunas estarão presentes na tabela do relatório;
- ```group-break-headers``` (boolean) : define se as quebras devem-ser agrupadas em apenas uma linha;
- ```breaks``` (array<[break](#break)>, opcional) : define as quebras do relatório;
- ```sorting``` (array<string>, opcional): _array de strings_ que estipula a ordenação dos dados. Cada _string_ é constituida pelo campo a ser ordenado e o tipo de ordenação ```nome_campo ASC``` (ascendente)  ou ```nome_campo DESC``` (descendente).

```json
{
    "metaData": {
        "header-information": { "..." },
        "headers": [ "header", "header", "..." ],
        "group-break-headers": true,
        "breaks": [ "break", "break", "..." ],
        "sorting": [ "id_usuario ASC", "cod_item DESC", "..." ],
        "query": "query"
    }
}
```
#### header-information

Contém informações gerais do relatório:
- ```business-name``` (string, opcional): nome da empresa;
- ```cnpj``` (string, opcional) : cnpj da empresa;
- ```report-name``` (string) : nome do relatório;
- ```date``` (string) : data de geração do relatório;
- ```filters``` (array<string>): _array_ contendo os filtros utilizados no relatório;

```json
{
    "business-name" : "IPMMI-HOSPITAL E MATERNIDADE MARIETA KONDER BORNHAUSEN",
    "cnpj": "60.194.990/0022-00",
    "report-name": "Relatório Honorário Médico",
    "date": "10-12-2012 15:00",
    "filters": [ "Número de Requisição: 2867", "Quantidade de Items: 2" ]
}
```
#### header

Contém propriedades que definem como a coluna de dado será apresentada na tabela do relatório:
- ```field``` (string): nome de propriedade presente no objeto de retorno da pesquisa realizada conforme o objeto ([query](#query));
- ```type``` (string): string descrevendo o tipo de campo: _string_, _number_ ou _boolean_;
- ```style``` (objeto): especifica o alinhamento de determinado campo. ```{ "hAlignment": "string" }``` pode conter os valores: ```left``` (a esquerda), ```right``` (a direita), ```center``` (centralizado);
- ```description``` (string): campo de descrição da coluna presente no cabeçalho da tabela;
- ```showAggregation``` (boolean): define se coluna mostrará valor agregado no rodapé geral.
- ```aggregationType``` (string): define qual função de agregação deve ser utilizada: _sum_ (soma de todos campos), _last_ (conservar último campo), _count_ (contagem de campos);
- [```formatOptions```](#formatOptions) (objeto): objeto que define como os valores devem ser formatados;
- [```expression```](#expression) (objeto): define expressão a ser aplicada em campo.

```JSON
{
    "field": "dataHoraLembrete",
    "type": "date",
    "style": {
        "hAlignment": "left"
    },
    "description": "Data Lembrete",
    "showAggregation": false,
    "aggregationType": "last",
    "formatOptions": {
        "type": "date",
        "format": "DD/MM/YYYY - HH:mm"
    }
}
```

#### break
O objeto _break_ define o campo utilizado para quebra de relatório. Cada _break_ deve conter as seguintes propriedades:
- ```field``` (string): nome de propriedade presente no objeto de retorno da pesquisa realizada conforme o objeto ([query](#query));
- ```descriptions``` (array<objeto>): contém campos que devem ser utilizados para descrição de quebra. Deve possuir o seguinte formato: ```{ "description": "Descrição para campo", "field": "nome_propriedade" }```;
- ```order``` (string): define o tipo de ordenação "ASC" (ascendente) e "DESC" (descendennte);  
- ```footerDescription``` (string): descrição para rodapé;
- ```footerFields``` (array<objeto>, opcional) : define quais campos de rodapé devem ser mostrados e quais funções de agregação cada campo possui (_sum_, _last_, _count_). O objeto deve respeitar o seguinte formato: ```{ "field": "campo", "aggregationType": "funcao_de_agregacao" }```. 

```JSON
{ 
    "field": "numeroRequisicao",
    "descriptions": [{ "description": "Requisicao", "field": "numeroRequisicao" }],
    "order": "ASC",
    "footerDescription": "Total por Requisicao",
    "footerFields": [
	{ "field" : "items.valorUnitario", "aggregationType": "sum" },
	{ "field" : "items.descricao", "aggregationType": "count" }
    ]
}
```

#### formatOptions

```formatOptions``` define a forma como os dados devem ser formatados. Este objeto pode conter as propriedades opcionais ```sufix``` e ```prefix``` que definem um sufixo e prefixo a ser aplicado em conjunto do valor. Além disso o objeto pode conter a propriedade ```type``` que define outros atributos para especificação do tipo de formatação do campo. A seguir estão a definição dos objetos conforme ```type```:

##### type: string
- ```maxLength``` (number): define o tamanho máximo de caracteres que o número possui;
- ```trucateMode``` (number) : realiza truncamento por ```0``` (palavra) ou ```1``` (linha);
- ```showEllipsis``` (boolean): mostra elipses quando atingir ```maxLength```;
- ```trim``` (boolean): remove espaços em branco no começo e fim de linha;
- ```charCase```(number): muda todos caracteres para ```1``` (caixa alta) ou  ```2``` (caixa baixa);
- ```firstCharCase``` (number): muda primeiro caracter de lina para ```1``` (caixa alta) ou ```2``` (caixa baixa);
- ```wordFirstCharCase``` (number): muda caractere de cada palavra para ```1``` (caixa alta) ou ```2``` (caixa baixa).

```JSON
{
  "maxLength": "number",
  "truncateMode": "0|1",
  "showEllipsis": "bollean",
  "trim": "boolean",
  "charCase": "1:Uppercase|2:lowercase",
  "firstCharCase": "boolean",
  "wordFirstCharCase": "1:Uppercase|2:lowercase"
}
```

##### type: number
- ```showThousandSeparator``` (boolean): define se deve mostrar separador de centenas;
- ```thousandSeparator``` (string): define o separador de centenas;
- ```decimalSeparator``` (string): separador de decimais. Mostra separador por padrão ou remove separador definido ```0```;
- ```decimals``` (number): Quantidade de casas decimais a serem exibidas;
- ```forceDecimals``` (boolean): Fixa quantidade de casas decimais ao valor de ```decimals```;
- ```maxWidth``` (number): Acrescenta preenchimento de espaços vazios caso número de casas decimais for menor a ```decimals```;
- ```scaleTextAsDecimalSeparator``` (boolean): utiliza o multiplicador definido em ```scales``` como separador conforme quantidade de casas decimais da escala.
- ```scales``` (array<objeto>): Define os tipos de escalas a serem utilizadas. A escala com número absoluto maior possui maior precedência no array. Deve seguir o formato: ```{ "factor": "number", "text": "string" }```. 

```JSON
{
  "thousandSeparator": "string",
  "showThousandSeparator": "boolean",
  "decimalSeparator": "string",
  "decimals": "number",
  "forceDecimals": "boolean",
  "maxWidth": "number",
  "scaleTextAsDecimalSeparator": "boolean",
  "scales": [
    {
      "factor": "number",
      "text": "string"
    }
  ]
}
```

##### type: boolean
Substituição dos valores valores booleanos ```true``` e ```false```;

```JSON
{ 
    "trueText": "string",
    "falseText": "string"
}
```

##### type: date
Formatação para datas. Recebe o mesmo padrão de formato de datas utilizado pela biblioteca ```moment```;

```JSON
{
    "format": "string"
}
```

##### type: mapping
Substituição do valor do campo conforme text definido.

```JSON
{ 
    "options": [ { "value": "string", "text": "string" } ] 
} 
```

##### type: replace
Substituição do valor do campo conforme expressão regular para campo definido em ```replacement```.
```JSON
{ 
    "regex": "string(RegExp)",
    "replacement": "string"
}
```

#### expression

```expression``` define expressão a ser aplicada a campo. Este objeto contém a propriedade ```type``` que define o tipo de expressão a ser aplicada. Os tipos que ```type``` pode receber são:
    
- *exp* (string): define uma função a ser aplicada. Este objeto contém ```fn``` (a função a ser aplicada) e ```args``` (os argumentos que serão utilizados pela função) :
    - ```fn``` (string): define a função a ser utilizada ```concat``` ou ```ternary```.
    - ```args``` (array): define argumentos a serem utilizados pela função. Pode ser definido tanto por variáveis ou literais (```variable```, ```literal```) quanto por outras expressões (```exp```) contendo funções.
- *field* (string): define um campo que deve ser utilizado como argumento da função. Possui o formato: ```{ "type": "field", "value": "valor" }```;
- *literal* (string): define um literal que deve ser utilizado como argumento da função. Possui o formato: ```{ "type": "literal", "value": "valor" }```.

```json
{
    "type": "exp",
    "exp": {
        "fn": "ternary",
        "args": [
            { 
                "type": "variable",
                "field": "proprietario.numeroRequisicao"
            },
            {
                "type": "exp",
                "exp": {
                    "fn": "concat",
                    "args": [
                        {
                            "type": "literal",
                            "field": " - "
                        },
                        {
                            "type": "variable",
                            "field": "proprietarioType"

                        },
                        {
                            "type": "variable",
                            "field": "proprietario.numeroRequisicao"
                        }
                    ]
                }
            },
            {
                "type": "variable",
                "field": "proprietario.quantidade"
            }
        ]
    }
}
```

## Exemplo

```JSON
{
    "metaData": {
        "header-information": {
            "report-name": "Relatório de Pendências",
            "date": "10/2012",
            "filters": []
        },
        "headers": [
            {
                "field": "dataHoraLembrete",
                "type": "date",
                "style": {
                    "hAlignment": "left"
                },
                "description": "Data Lembrete",
                "showAggregation": false,
                "aggregationType": "last",
                "formatOptions": {
                    "type": "date",
                    "format": "DD/MM/YYYY - HH:mm"
                }
            },
            {
                "field": "proprietarioId",
                "expression": {
                    "type": "exp",
                    "exp": {
                        "fn": "ternary",
                        "args": [
                            { 
                                "type": "variable",
                                "field": "proprietario.numeroRequisicao"
                            },
                            {
                                "type": "exp",
                                "exp": {
                                    "fn": "concat",
                                    "args": [
                                        {
                                            "type": "literal",
                                            "field": " - "
                                        },
                                        {
                                            "type": "variable",
                                            "field": "proprietarioType"

                                        },
                                        {
                                            "type": "variable",
                                            "field": "proprietario.numeroRequisicao"
                                        }
                                    ]
                                }
                            },
                            {
                                "type": "exp",
                                "exp": {
                                    "fn": "concat",
                                    "args": [
                                        {
                                            "type": "literal",
                                            "field": " - "
                                        },
                                        {
                                            "type": "variable",
                                            "field": "proprietarioType"
                                        },
                                        {
                                            "type": "variable",
                                            "field": "proprietarioId"
                                        }
                                    ]
                                }
                            }
                        ]
                    }
                },
                "type": "number",
                "style": {
                    "hAlignment": "left"
                },
                "description": "Nº Requisição/Cód. Item",
                "showAggregation": false,
                "aggregationType": "last",
                "formatOptions": {
                }
            }
        ],
        "breaksGrouping": false,
        "breaks": [
        ],
        "sorting": ["dataHoraLembrete ASC"]
    },
    "mainModel": "pendencia",
    "query" : {
        "filter": {
            "include": ["proprietario"],
            "where": {
                "proprietarioType": "TIPO DO PROPRIETARIO",
                "proprietarioId": "IDENTIFICADOR DO PROPRIETARIO"
            }
        }
    }
}
```



