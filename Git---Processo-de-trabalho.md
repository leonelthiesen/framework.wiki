Com base nas nossas necessidades resolvemos adotar um modelo de trabalhar com o git um pouco diferente a mais convencional (GitFlow), alterando um pouco a forma de se trabalhar para que possamos ter agilidade no desenvolvimento sem perder a segurança de código.

Abaixo irão poder ver um pequeno esquema ilustrado e como funciona o processo de trabalho que iremos utilizar no git.

![](https://i.imgur.com/SETUbrh.png)

### Branchs Infinitas
Iremos sempre trabalhar com apenas uma branch infinita e ela irá se chamar **Master**. Essa branch será o que refletirá o que estará no servidor atualizado e que os clientes tem acesso, em suma, quando atualizada a master os servidores que possuem os sistemas daquele projeto em questão devem ser atualizados em seguida.

Tudo o que estiver na master deve estar bem homologado, testado e aprovado. A master deve permanecer livre de commits diretos e sujeiras de código **sempre**.

E para concluir **toda branch seja ela de releases, bugfix ou feature deve ser criada a partir da master**. Considerando que a master é a versão mais estável e segura, sem sujeiras ou erros ela é ponto mais seguro para se criar uma branch garantindo que a branch criada comece sem erros, sujeiras de código ou alterações de outras features não homologadas e aprovadas.

### Iniciando uma Feature
Para se iniciar uma feature iremos fazer um check out na branch **master** e iremos criar uma branch a partir dela.

Todas as features devem ter um padrão de nomenclatura, esse padrão irá ser seguinte maneira. O desenvolvedor irá identificar qual é o chamado/item do chamado que originou aquela demanda e irá usar aquele número para identificar a branch o do que ele se trata uma implementação (feat) ou correção (fix).

Caso o desenvolvedor for trabalhar em todo um chamado a branch irá conter o tipo de trabalho (**feat_** ou **fix_**) seguido pelo **número do chamado**. **Exemplo**: feat_20001;
Caso o desenvolvedor for trabalhar em apenas um item do chamado a branch deve conter o tipo de trabalho (**feat_** ou **fix_**) seguido pelo **número do chamado** e por um **.** e o **número do item**. **Exemplo**: fix_20001.1;

Após criada a branch do feature fazer um **check out** na mesma e iniciar as alterações solicitadas no chamado do portal micromed.

Após a conclusão do chamado devem ser commitadas e realizado o push de todas as alterações.
Em caso de as alterações forem no front-end deve-se realizar os comandos **ng build** e **ng build --prod** para conferir se não ficou nenhum erro para trás.

Após todas as modificações serem commitadas é necessário fazer um check out na branch de release ao qual aquele chamado pertence e fazer o merge da branch do feature trabalhado.
Caso a branch do release ao qual aquele chamado não esteja criada ainda, será necessário que o desenvolvedor a crie e após isso realizar o merge.

### Branch de Releases
Para criar a branch de releases iremos fazer um check out na branch **master** e iremos criar uma branch a partir dela.

Todos os releases devem ter um padrão de nomenclatura, esse padrão irá ser da seguinte maneira. O desenvolvedor irá verificar qual é a versão a ser atualizada no sistema naquele release e informar o nome com a palavra **release**, seguido por um **_** e o **número da versão**. **Exemplo**: releases_1.2.1;

Quando todos os chamados do release forem feitos merge dentro da **branch dos releases** será necessário pegar o conteúdo da branch e disponibilizar para ser testado e homologado.

Quando tudo estiver aprovado e finalizado será necessário fazer um **check out na master** e fazer o merge da branch do release em questão. Feito o merge só será necessário fazer o push do merge e estará finalizada a atualização do release.

### Realizando um concerto de bug
Em caso de um bug ou erro que deva ser corrigido com certa urgência no servidor iremos fazer o mesmo processo que é feito com uma feature e com os releases porém contendo somente o chamado do bug ou erro.

Irá ser criado uma branch a partir da **master** com o tipo de trabalho (_feat ou _fix) com o número do **chamado ou chamado e item** mencionado na explicação da nomenclatura dos features.

Após criado o branch para a correção do bug ou erro deve se fazer um **check out** nessa branch, realizar a correção e fazer o commit e push da branch e seu conteúdo.

Feito isso será criado uma branch de release a partir da **master** com a **palvra release_ e o número da versão do release** conforme explicado na parte da nomenclatura das releases.

Após criada a branch do release deve-se fazer um **check out** na mesma e fazer o merge da branch em que foi feita a correção do bug ou erro e disponibilizar o conteúdo da branch de release para testes e homologação.

Depois de aprovada o release com a correção do bug ou erro é feito um **check out na master** e realizado o merge da branch do release. Após isso é só realizar o push do commit gerado no merge.

### Padrão de mensagens de commits
Para mantermos um padrão de visualização e entendimento dos commits feitos dentro das branchs vamos seguir a seguinte orientação:

Iremos informar o tipo de trabalho (feat_ ou fix_) seguido pelo número ou número ponto item do chamado em pequeno resumo de que alterações estão sendo feitas dentro daquele commit. **Exemplo**: feat_20001.5 - Criado novos componentes para a tela de lista de usuários.

### Orientação do número da versão do release
Para manter um padrão comum do número da versão de um release iremos seguir o mesmo padrão de numeração de versão utilizada pelo GitHub, essa numeração sempre será composta de **3 números** divididos por **. (ponto)**. Exemplo: release_3.7.18.

O primeiro número que aparece da esquerda para direita deve ser alterado quando existem grandes alterações nos releases que impactam em até mesmo em coisas que não foram alteradas e que mexem de certa forma com o funcionamento total do sistema.

O segundo número que aparece da esquerda para a direita deve ser alterado quando existem chamados que foram feitos ou alterados mas que não tem grande impacto ou não alteram o funcionamento geral do restante do sistema.

O terceiro número que aparece da esquerda para a direita deve ser alterado quando o releases possui ou se trata de uma correção de bug ou erro dentro do sistema.

Cabe a equipe de desenvolvimento identificar os chamados que irão estar dentro de cada release e verificar o que eles alteram e fazem dentro do sistema para chegar ao número correto da versão do release.

### Outras orientações
Para concluir, toda feature, bugfix devem ter origem em um chamado ou item do portal micromed sem excessões.
E todos os releases devem ter o número da sua versão informado corretamente de acordo com as alterações realizadas nele.