Com base nas nossas necessidades resolvemos adotar um modelo de trabalhar com o git um pouco diferente a mais convencional (GitFlow), alterando um pouco a forma de se trabalhar para que possamos ter agilidade no desenvolvimento sem perder a segurança de código.

### Branchs Infinitas
Iremos sempre trabalhar com apenas uma branch infinita e ela irá se chamar **Master**. Essa branch será o que refletirá o que estará no servidor atualizado e que os clientes tem acesso, em suma, quando atualizada a master os servidores que possuem os sistemas daquele projeto em questão devem ser atualizados em seguida.

Tudo o que estiver na master deve estar bem homologado, testado e aprovado. A master deve permanecer livre de commits diretos e sujeiras de código **sempre**.

E para concluir **toda branch seja ela de realese, bugfix ou feature deve ser criada a partir da master**. Considerando que a master é a versão mais estável e segura, sem sujeiras ou erros ela é ponto mais seguro para se criar uma branch garantindo que a branch criada comece sem erros, sujeiras de código ou alterações de outras features não homologadas e aprovadas.

### Iniciando uma Feature
Para se iniciar uma feature iremos fazer um check out na branch **master** e iremos criar uma branch a partir dela.

Todas as features devem ter um padrão de nomenclatura, esse padrão seguirá da seguinte maneira. O desenvolvedor irá identificar qual é o chamado/item do chamado que originou aquela demanda e irá usar aquele número para identificar a branch.

Caso o desenvolvedor for trabalhar em todo um chamado a branch irá conter o número do chamado. **Exemplo**: 20001;
Caso o desenvolvedor for trabalhar em apenas um item do chamado a branch deve conter o número do chamado seguido por um "." e o número do item. **Exemplo**: 20001.1.

Para concluir, toda feature deve ter origem em um chamado ou item do portal micromed sem excessões.