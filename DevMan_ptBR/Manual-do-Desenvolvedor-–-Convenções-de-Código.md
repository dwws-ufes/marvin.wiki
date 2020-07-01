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

Além disso, métodos devem ser comentados internamente (comentários normais, não JavaDoc) de forma a auxiliar na leitura do código do método, sem exageros (um comentário por linha de código) mas também sem deixar sem comentário algum um método com muitas linhas de código.

Por fim, se por algum motivo você não puder ou quiser documentar a classe naquele momento, utilize as tags Eclipse `TODO` ou `FIXME` (esta última para questões mais graves), que depois podem ser acessadas na visão _Markers_, na categoria _Java Task_.

Como exemplo das recomendações acima, veja a classe `InstallSystemServiceBean` [:link:](https://github.com/dwws-ufes/marvin/blob/master/src/main/java/br/ufes/informatica/marvin/core/application/InstallSystemServiceBean.java).


:arrow_right: [Implementação: como organizar seus testes](Manual-do-Desenvolvedor-–-Organização-dos-Testes)

:arrow_up: [Voltar ao índice](Manual-do-Desenvolvedor)
