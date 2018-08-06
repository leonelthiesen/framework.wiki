# Renderizador de Relatórios

O serviço expõe ponto de acesso da api do backend ```/relatorio```, e possui como funcionalidade a renderização de relatórios com base em **consulta** e **arquivo de configurações** contidos em objeto ```JSON``` inserido no corpo de requisição ```POST```.

## Objeto de configuração

O objeto de configuração define a forma como o relatório será apresentado. Possui duas propriedades principais: ```metaData``` e ```query```.
- ```metaData``` : Define como os dados serão representados.
- ```query``` : Define quais dados serão apresentados. O formato do objeto aceito é compatível com a API Node de Loopback.

### metaData
```metaData``` precisa conter as seguintes propriedades:
- ```header-information```: 
- ```headers``` : define a coluna a ser apresentada em relatório. Cada _header_ de seguir o seguinte [formato](#header)
- ```group-break-headers``` : define se as quebras devem-ser agrupadas em apenas uma linha.
- ```breaks``` : define quais as quebras que devem ser realizadas


O objeto ```JSON``` a seguir exemplifica a utilização da funcionalidade:

```json
{
    "metaData": {
        "header-information": {
            "report-name": "Relatório de Pendências",
            "date": "10/2012",
            "filtros": [ "" ]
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
            }, {...}]



```
#### header




O interface ```geradorPdfService``` é responsável por implementar a lógica de renderização do relatório e possui como parâmetros:
- ```isLandscape``` : Para definição 
- ```size``` : objeto de tipo ```{ height: string, width: string }``` que define tamanho de página do relatório.
- ```templatePath``` : define o caminho no backend para _template_ de relatório.
- ```metaData``` :  define características de organização da tabela do relatório.
- ```data``` : define consulta para api do backend que retorna os dados que serão utilizados no relatório.



