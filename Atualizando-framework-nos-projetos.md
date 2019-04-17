Com o fim de resolver a questão de atualização de framework em outros projetos, foi estudado diversas possibilidades, a que melhor irá servir para nós no momento será a apresentada nessa documentação;

### Inicio
Tudo irá ser definido com o merge no repositório do framework, hoje conhecido como pact-control. Ao atualizar a master desse repositório devem ser separados tanto os commits na branch de trabalho quanto os merges para a master.

Os commits na branch onde o desenvolvedor está trabalhando devem ser separados pelo que é de framework e o que é de projeto, ou seja, nada do pact-control em si ou relacionado a projeto deve ser commitado junto com qualquer arquivo relacionado ao framework. Sendo assim, se o desenvolvedor fosse fazer 2 commits, a partir de agora terá de fazer 4, dois só com os arquivos de framework e dois só com arquivos do projeto (pact-control).