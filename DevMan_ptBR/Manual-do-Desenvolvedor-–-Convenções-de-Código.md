Usar a mesma convenção de código facilita o trabalho colaborativo num mesmo projeto. Esta parte do manual reune as regras referentes ao código-fonte e demais componentes do projeto Marvin.


## Uso do inglês

Apesar deste manual estar em português para facilitar o entendimento por parte dos estudantes envolvidos no projeto, todo o código-fonte, documentação (incluindo comentários no código-fonte), mensagens de _commit_, páginas da Wiki (com exceção deste manual), _issues_, etc. devem estar preferencialmente em inglês.


## Formatação do código-fonte

O projeto Marvin segue o guia de estilo de código-fonte da Google: [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html). Apesar da leitura do guia ser interessante, não é necessário que o mesmo seja decorado e que o programador esteja o tempo todo preocupado se está violando alguma regra. O que se recomenda é:

1. Faça o download do [formatador Eclipse para Java associado ao guia](https://github.com/google/styleguide/blob/gh-pages/eclipse-java-google-style.xml) (utilize o botão _Raw_ para obter o conteúdo do arquivo e salvá-lo);

2. No Eclipse, abra as _Preferences_, acesse o item _Java > Code Style > Formatter_, clique no botão _Import..._ e importe o arquivo que você copiou do _Google Style Guide_;

3. Ao criar ou editar um arquivo de código, utilize a funcionalidade _Source > Format_ do Eclipse, disponível quando se clica com o botão direito em alguma área em branco do editor Java.

Para que as páginas Web sejam formatadas também seguindo as regras desta convenção de código, ainda em _Preferences_  acesse o item _Web > HTML Files > Editor_ e configure:

* _Line width_: 100;
* _Indent using spaces_;
* _Indentation size_: 2.

Faça o mesmo em _JSON > JSON Files > Editor_ para arquivos `.json`, em _Web > CSS Files > Editor_ para arquivos `.css` e em _XML > XML Files > Editor_ para arquivos `.xml`.


## Documentação do código (comentários)

O código-fonte deve ser comentado utilizando [JavaDoc](https://www.oracle.com/technical-resources/articles/java/javadoc-tool.html) [conforme o Google Java Style Guide](https://google.github.io/styleguide/javaguide.html#s7-javadoc):

* Ao menos em [todas as classes públicas e em todos os membros públicos e protegidos destas classes](https://google.github.io/styleguide/javaguide.html#s7.3-javadoc-where-required);
* Com exceção de [métodos muito óbvios](https://google.github.io/styleguide/javaguide.html#s7.3.1-javadoc-exception-self-explanatory), como métodos get/set por exemplo;
* Com exceção de [métodos sobrescritos](https://google.github.io/styleguide/javaguide.html#s7.3.2-javadoc-exception-overrides), que basta que tenham a anotação `@Override`.

No comentário JavaDoc da classe, sugere-se incluir a _tag_ `@author` com o nome do criador da classe e preferencialmente sua URL no GitHub.

Além disso, métodos devem ser comentados internamente (comentários normais, não JavaDoc) de forma a auxiliar na leitura do código do método, sem exageros (ex.: um comentário por linha de código) mas também sem deixar sem comentário algum um método com muitas linhas de código.

Por fim, se por algum motivo você não puder ou quiser documentar a classe naquele momento, utilize as tags Eclipse `TODO` ou `FIXME` (esta última para questões mais graves), que depois podem ser acessadas na visão _Markers_, na categoria _Java Task_.

Como exemplo das recomendações acima, veja a classe `InstallSystemServiceBean` [:link:](https://github.com/dwws-ufes/marvin/blob/master/src/main/java/br/ufes/informatica/marvin/core/application/InstallSystemServiceBean.java).


## Registros de eventos (_logging_)

Outra convenção do Marvin é o uso da API `java.util.logging` para registro de eventos (_logging_). A classe `InstallSystemServiceBean` [:link:](https://github.com/dwws-ufes/marvin/blob/master/src/main/java/br/ufes/informatica/marvin/core/application/InstallSystemServiceBean.java) também serve de exemplo neste caso. Um `Logger` [:link:](https://docs.oracle.com/en/java/javase/13/docs/api/java.logging/java/util/logging/Logger.html) deve ser criado como uma constante privativa da classe e com base em seu nome canônico. Ao implementar um determinado método, incluir mensagens de _log_ utilizando o nível (`Level` [:link:](https://docs.oracle.com/en/java/javase/13/docs/api/java.logging/java/util/logging/Level.html)) apropriado (para mais detalhes, veja [a documentação]((https://docs.oracle.com/en/java/javase/13/docs/api/java.logging/java/util/logging/Level.html)) do tipo enumerado `Level`):

* `SEVERE`: indica uma falha séria (prioridade mais alta entre os níveis);
* `WARNING`: indica um potencial problema;
* `INFO`: mensagens de informação (geralmente este nível é o limite do que vai pro console);
* `CONFIG`: mensagens relativas à configuração interna do sistema;
* `FINE`: mensagens de rastreamento detalhado;
* `FINER`: mensagens de rastreamento detalhado, ainda mais específicas;
* `FINEST`: mensagens de rastreamento detalhado, mais específicas de todas (prioridade mais baixa entre os níveis).

No exemplo, o nível `INFO` é usado para indicar que a funcionalidade de instalação do sistema foi chamada, o nível `SEVERE` foi usado no caso das exceções não recuperáveis e os níveis `FINE` e `FINER` são usados para registrar os diferentes passos que compõem esta funcionalidade.

A camada (pacote) que você está desenvolvendo também afeta os níveis de _logging_ utilizados. No controlador, as mensagens de _logging_ usam níveis de prioridade mais baixos (ex.: `FINEST` para indicar os diferentes passos que compõem os métodos) do que no _back-end_ (aplicação e persistência).


:arrow_right: [Implementação: como organizar seus testes](Manual-do-Desenvolvedor-–-Organização-dos-Testes)

:arrow_up: [Voltar ao índice](Manual-do-Desenvolvedor)
