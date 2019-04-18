Com o fim de resolver a questão de atualização de framework em outros projetos, foi estudado diversas possibilidades, a que melhor irá servir para nós no momento será a apresentada nessa documentação;

### Inicio
Os commits feitos pós merge do framework devem conter a mensagem padrão de merge do git, em caso de conflitos, os arquivos conflitados devem estar na mensagem.
**Exemplo**: 
`Merge remote-tracking branch 'origin/fix_19999.34'`

`# Conflicts:`
`#	server/boot/script/project/002.js`

Após realizado o merge e commit, o programador precisa fazer o push das alterações para a origin.

### Pegando as alterações do framework
Depois que for detectado que a versão atualizada do framework está estável e que há uma necessidade de atualizar os arquivos em outros projetos o programador irá pegar as alterações do commit desejado e extrair para um arquivo zip com toda a estrutura de pastas do framework corretamente.

Para fazer isso será necessário utilizar uma ferramenta do git para gerar um arquivo. Essa ferramenta no caso é um comando para realizar no terminal.

Para realizar o comando você precisa estar na pasta do seu repositório local.
Exemplo: `D:\ cd Projetos\Framework\framework-back-end`.

Depois o programador irá rodar o seguinte comando: **git diff-tree -r --no-commit-id --name-only --diff-filter=ACMRT ID_COMMIT | tar -czf LOCAL_EXPORTAÇÃO/commit-files.tgz -T -**
Exemplo: `git diff-tree -r --no-commit-id --name-only --diff-filter=ACMRT c92356295435fcd4522bdb2da7da94c53c869cbe | tar -czf /d/commit-files.tgz -T -`.

No caso para o programador precisa apenas do ID do commit e do local para onde ele quer exportar. Para pegar o ID do commit o programador pode acessar o gitlab e ir até o commit para obter seu ID ou caso possua smartgit pode clicar com o botão direito em cima do commit no Journal e selecionar a opção: **Copy ID**.
**Observação**: O programador deve estar com um checkout na master e as alterações desejadas devem estar lá commitadas antes e realizadas o push antes de rodar esse comando.

Ao realizar esse comando o git irá criar um arquivo tgz que é um tipo de compactador, esses arquivos podem ser abertos com o zip, winrar e bibliotecas semelhantes. Esse arquivo descompactado e seu conteúdo extraído.

### Atualizando os projetos
Para atualizar os projetos o programador irá pegar todo o conteúdo da pasta extraída pelo passo anterior no comando do git, copiar esses arquivos e ir aos repositórios do projeto e colar;
**Observação 1**: Antes de colocar os arquivos em qualquer repositório de projeto, certifique-se que esteja com checkout na master do projeto e que ela seja atualizada com um Pull. Para não correr riscos de confundir arquivos certifique-se também que não tenha nenhum arquivo alterado no projeto sem ter feito commit.
**Observação 2**: O conteúdo que o programador irá copiar deve ser somente o conteúdo do interior da pasta extraída, ou seja somente o que estiver dentro da pasta: **commit-files**, não é necessário copiar nenhum outro arquivo externo a pasta e nem mesmo a própria pasta **commit-files**, somente seu conteúdo.

Após ter colocado todos os arquivos no repositório do projeto desejado é necessário que o programador confira todas as mudanças do framework e o que elas irão alterar no projeto, para que se tenha certeza de que o que irá ser atualizado é somente o desejado. Para fazer isso o programador precisa verificar as mudanças que ocorreram após ter colado os arquivos, para isso sugiro utilizar uma ferramenta de comparação de mudanças de código do git, para que esteja claro o que está sendo alterado após a atualização. Sugestão de ferramenta: SmartGit, com ele é possível verificar todos os arquivos que sofreram mudança após colocar o conteúdo do framework dentro da pasta do projeto.
**Observação**: As mudanças nos arquivos devem ser conferidas manualmente de arquivo por arquivo.

Em caso de alguma mudança não poder ser atualizada o programador deve conferir com os superiores se ele irá descartar o arquivo que contém as alterações ou só levar os trechos de códigos que não correspondem aquela mudança que não deve ser atualizada.

### Realizando o commit dos arquivos do framework
Depois de conferir e garantir que todas as mudanças de todos os arquivos atualizados no repositório estão corretos o programador irá selecionar todos esses arquivos e irá fazer um commit, a mensagem do commit deve ser: **Atualização do framework - Versão: NÚMERO.DA.VERSÃO**. Exemplo: `Atualização do framework - Versão: 1.5.3`.

### Orientações finais
A atualização do framework em outros repositórios de projetos não é difícil de se fazer, porém deve ser feita com cautela para que nenhum projeto seja atualizado com arquivos inválidos ou desfeito atualizações do próprio projeto a ser atualizado com a versão do framework, por isso é necessário seguir com calma e cuidado todos os paços acima citados.

Para utilizar os comandos do git sugiro que baixe a ferramenta: **Git Bash**, ele é um terminal feito para se trabalhar com git, pois alguns dos comandos como o citado para exportar os arquivos não irá funcionar no prompt de comandos do windows sem realizar alguns ajustes e configurações no windows;