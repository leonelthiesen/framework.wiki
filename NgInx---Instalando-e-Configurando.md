Foi realizado uma pesquisa para verificar se valeria a pena trocar o Apache pelo NgInx, essa pesquisa se tornou boa para entendermos melhor sobre nossas necessidades e por isso decidimos fazer a troca e usar o NgInx;

## Instalação
### Windows
Para instalar o NgInx é necessário baixa-lo através do link: [http://nginx.org/en/download.html](http://nginx.org/en/download.html).

Após o download da versão mais recente é necessário extrair o conteúdo para o local desejado;

### Linux
Para instalar o NgInx é necessário rodar os seguintes comandos: `sudo apt-get update` e `sudo apt-get install nginx`;

## Configuração
Necessário ir até o local onde foi instalado/extraído o NgInx abrir e abrir o arquivo `conf\nginx.conf` no caso do Windows ou `/etc/nginx/nginx.conf` no caso do Linux;

Após abrir o arquivo procure pelo objeto `server` dentro do objeto `http`;

Dentro do objeto `server` altere os valores das propriedades `listen` e `server_name` para o que você desejar;

Após a alteração salve e feche o arquivo;

## Inserindo conteúdo no NgInx
Para inserir qualquer conteúdo no NgInx é necessário pega-lo após buildar o projeto dentro da pasta dist do mesmo;

Após realizar cópia desse conteúdo, vá ao local onde foi instalado/extraído o nginx e procure pela pasta `html` no caso do Windows ou `/var/www/html` no caso do Linux. Após encontrar coloque os arquivos copiados dentro da pasta.

Feito isso pode iniciar o NgInx com o comando: `start nginx`;

## Usando certificados SSL
Para usar algum certificado ssl dentro do nginx é necessário abrir seu arquivo de configuração no local onde foi instalado/extraído o nginx e procure pelo arquivo `nginx\conf\nginx.conf` no caso do Windows ou `/etc/nginx/nginx.conf` no caso do Linux.

Ao abrir o arquivo procure pelo objeto `server` e dentro dele pela propriedade `listen`. Ao lado do número informado no lsiten é necessário adicionar `ssl` para que o nginx saiba que está usando um certificado.

Feito a alteração acima é necessário adicionar também duas propriedades dentro do objeto `server`:

* `ssl_certificate` e ao seu lado `Caminho do certificado.crt`. Exemplo: `ssl_certificate C:/newserver.crt;`
* `ssl_certificate_key` e ao seu lado `Caminho do certificado.key`. Exemplo: `ssl_certificate C:/newserver.key;`

Feito as alterações acima salve e feche o arquivo.

## Usando redirecionamento de proxy
Para usar o redirecionamento de proxy é necessário abrir o arquivo de configuração no local onde foi instalado/extraído o nginx e procure pelo arquivo `nginx\conf\nginx.conf` no caso do Windows ou `/etc/nginx/nginx.conf` no caso do Linux.

Após abrir o arquivo vá até o objeto `server` e crie um novo objeto chamado `location` e ao seu lado insira a rota desejada, exemplo:

> location /api/ {

> }

Feito isso dentro do objeto `location` criado é necessário adicionar algumas seguintes configurações:

* `rewrite /ROTA UTILIZADA NO LOCATION/(.*) /$1  break;`
* `proxy_pass         ENDEREÇO DA API;`
* `proxy_redirect     off;`
* `proxy_set_header   Host $host;`

Exemplo: 

> 		location /back/ {
> 			rewrite /back/(.*) /  break;
> 			proxy_pass         http://localhost:5000;
> 			proxy_redirect     off;
> 			proxy_set_header   Host $host;
> 		}

Feito isso salve e feche o arquivo.

## Comandos NgInx
Iniciar: `start nginx`.

Parar: `nginx -s stop`.

Reiniciar: `nginx -s reload`.