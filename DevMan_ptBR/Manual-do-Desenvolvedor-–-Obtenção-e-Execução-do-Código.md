Neste ponto do manual, você deve estar finalmente pronto para obter o código do Marvin no seu computador e executá-lo, para enfim poder também trabalhar no projeto. Fazer isso vai envolver três passos: (i) configurar o Git e estar autorizado para manipular o repositório do Marvin; (ii) utilizar o Git no Eclipse para obter o código; (iii) criar o banco de dados, configurá-lo no WildFly e executar o Marvin.


## Configuração do Git

Ainda que seja óbvio, visto que este manual está hospedado no [GitHub](https://github.com/), você precisará de uma conta no GitHub para trabalhar no Marvin. Basta se [cadastrar gratuitamente](https://github.com/join), escolhendo um nome de usuário e uma senha e indicando seu e-mail.

Além da conta GitHub, você precisará do [software git](https://git-scm.com) instalado em sua máquina. A versão do Eclipse homologada para o Marvin possui integração com o git e não precisa de nenhuma instalação a mais para uso dentro do Eclipse. Caso você também queira usar o git no terminal, você pode [instalá-lo separadamente](https://git-scm.com/downloads). E caso você queira estudar um pouco sobre o assunto, recomendo este [tutorial sobre git](https://www.vogella.com/tutorials/Git/article.html) e/ou este [tutorial sobre git no Eclipse](https://www.vogella.com/tutorials/EclipseGit/article.html).

A configuração do Git pode ser feita de dentro do Eclipse, abrindo as configurações da IDE (_Eclipse > Preferences_ ou _Window > Preferences_) e selecionando a opção _Team > Git > Configuration_. Nesta tela, escolha a aba _User Settings_. Para o Marvin, o importante é que você configure seu nome e seu e-mail, preferencialmente usando o mesmo e-mail da sua conta GitHub. Caso você já tenha configurado o git na sua máquina antes, as informações já vão aparecer nesta tela. Caso não estejam aparecendo, clique em _Add Entry_ e adicione estas informações, utilizando como chaves (_Key_), respectivamente, `user.name` e `user.email`. A figura abaixo mostra um exemplo da configuração pronta (não se preocupe com os outros dados, apenas nome e e-mail são suficientes):

[[images/Obtencao-e-Execucao-do-Codigo-git-config.png]]

Para concluir, é preciso criar uma chave SSH na sua máquina e cadastrá-la no GitHub, para que o servidor te reconheça quando você usar o git para fazer o _download_ do projeto (`git clone`), bem como obter (`git pull`) e enviar (`git push`) código para o GitHub. O GitHub possui [documentação extensa](https://help.github.com/en/github/authenticating-to-github/about-ssh) sobre o uso de SSH para autenticação. Em resumo, o que você precisa fazer é o seguinte:

1. [Verificar se já existe uma chave SSH](https://help.github.com/en/github/authenticating-to-github/checking-for-existing-ssh-keys) cadastrada em sua máquina;

2. Se não tiver, [cadastrar uma nova chave SSH](https://help.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent);

3. [Cadastrar a parte pública da sua chave SSH na sua conta GitHub](https://help.github.com/en/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account);

4. [Testar se está funcionando](https://help.github.com/en/github/authenticating-to-github/testing-your-ssh-connection).

Caso a leitura das instruções acima em inglês esteja complicada, uma busca no Google por "cadastrar chave ssh no github" traz diversos tutoriais em português que você pode experimentar. Um exemplo é [este vídeo no YouTube](https://youtu.be/tjZEplICR5g), com um passo a passo em português.

Por fim, para ter acesso de escrita no repositório do Marvin é preciso fazer parte do [time de desenvolvedores do Marvin](https://github.com/orgs/dwws-ufes/teams/marvin/members). Para isso, entre em contato com o coordenador do projeto e informe seu nome de usuário GitHub para que ele possa adicioná-lo.


## Obtenção do código

Com o git devidamente configurado e tendo uma conta no GitHub com acesso SSH autorizado para o [repositório do Marvin](https://github.com/dwws-ufes/marvin), podemos obter o projeto de dentro do Eclipse, seguindo os passos abaixo:

1. No Eclipse, clique em _File > Import_;

2. Selecione a opção _Git > Projects from Git (with smart import)_ e clique _Next_;

3. Escolha a opção _Clone URI_ e clique _Next_;

4. No campo _URI_, insira `git@github.com:dwws-ufes/marvin.git`, que é o endereço do repositório do Marvin no GitHub (pode ser obtido clicando no botão _Clone or download_ e selecionando a opção SSH, se já não estiver selecionada, na página inicial do [repositório do Marvin](https://github.com/dwws-ufes/marvin)) e clique _Next_;

5. Assegure-se que todos os ramos estão marcados e clique _Next_;

6. Se quiser, especifique no campo _Directory_ em que diretório o código do Marvin será colocado e clique _Next_;

7. Na última tela, o _smart import_ deve ter detectado um projeto Eclipse no código que está sendo copiado, portanto basta clicar em _Finish_.

Ao concluir a importação, abra a visão _Markers_ para ver se há problemas. Muitas vezes isso acontece por diferenças na configuração do projeto nas máquinas dos diferentes desenvolvedores (seguindo este manual à risca essa diferença diminui, mas é tudo bastante gerenciável). Seguem algumas instruções para resolução de problemas (sugerimos fazê-las nesta ordem, pois muitas vezes a correção de um erro resolve também outros):

* _Java Build Path Problems > Unbound classpath container_: se este erro aparecer é porque o projeto está configurado para utilizar um JDK que você não tem na sua máquina. Para corrigir, clique com o botão direito no projeto e escolha _Properties_, vá até a seção _Java Build Path_, abra a aba _Libraries_, selecione o item _JRE System Library_ e clique em _Edit_. Escolha _Workspace default JRE_, que deve ser o [Java homologado para uso no Marvin]((Manual-do-Desenvolvedor-–-Instalação-de-Ferramentas-de-Desenvolvimento)). Caso não seja, selecione-o na opção _Execution environment_ ou _Alternate JRE_. Clique _Apply and Close_ e aguarde o Eclipse recompilar o projeto;

* _Faceted Project Problem > Target runtime ... is not defined_: se este erro aparecer é porque o projeto está configurado para usar um servidor WildFly diferente do configurado na sua máquina. Para corrigir, clique com o botão direito no projeto e escolha _Properties_, vá até a seção _Targeted Runtimes_ e escolha a [versão correta do WildFly instalado e configurado]((Manual-do-Desenvolvedor-–-Instalação-de-Ferramentas-de-Desenvolvimento). Aproveite e abra também a seção _Server_ e selecione seu servidor WildFly também ali (não é necessário, mas já adianta). Clique _Apply and Close_ e aguarde o Eclipse recompilar o projeto.

Se no seu caso ainda houver outros erros não listados acima, tente clicar no menu _Project > Clean_ e limpar o projeto para que seja recompilado. Em seguida, clique com o botão direito no projeto e escolha _Refresh_. Se erros persistirem, entre em contato com o coordenador do projeto. 

Caso não existam mais erros (:x:) no projeto (pode ter _warnings_ -- :warning: -- sem problema), você pode executá-lo no WildFly, porém vai precisar criar o banco de dados, como veremos a seguir.


## Criação do banco e execução do Marvin

O Marvin é capaz de criar as tabelas do banco de dados automaticamente, mas para isso é preciso: (i) criar o banco de dados no MySQL; (ii) criar um usuário que o Marvin possa usar e que tenha permissões completas no banco de dados recém-criado; e (iii) configurar uma fonte de dados (_datasource_) no WildFly com o nome esperado pelo Marvin (nome usado no arquivo _persistence.xml_). Segue o passo a passo:

1. Assegure-se que o servidor MySQL esteja executando na sua máquina, abra o MySQL Workbench e conecte-se ao servidor local;

2. Clique no botão para criação de um novo _schema_ de dados (evidenciado pela caixa vermelha na figura abaixo), para abrir uma aba de criação de novo _schema_ (nome técnico dado ao banco de dados da aplicação, já que "banco de dados" pode significar todo o servidor MySQL por exemplo). Preencha o campo _Schema Name_ com `marvin` e selecione `utf8mb4` no campo _Character Set_, como mostra a figura abaixo:

[[images/Obtencao-e-Execucao-do-Codigo-criacao-do-banco-01.png]]

3. Clique _Apply_ e, na janela que se abrirá com a SQL a ser executada, clique _Apply_ novamente. Clique em _Close_ para concluir a criação do _schema_ _marvin_ e pode fechar a aba de criação de _schema_. Verifique que o _schema_ _marvin_ agora aparece na lista de _Schemas_ ao lado esquerdo do MySQL Workbench;

4. Ainda na parte esquerda do MySQL Workbench, selecione a aba _Administration_ e abra a seção _Users and Privileges_. Clique no botão _Add Account_ e preencha _Login Name_ com `marvin`, _Limit to Hosts Matching_ com `localhost` e os campos _Password_ e _Confirm Password_ com `marvin` (ou o que quiser usar como senha, desde que se lembre na hora de configurar o WildFly). A figura abaixo ilustra a configuração. Clique em _Apply_;

[[images/Obtencao-e-Execucao-do-Codigo-criacao-do-banco-02.png]]

5. Em seguida, assegure-se que o usuário _marvin_ está selecionado na lista que se encontra do lado esquerdo da tela e siga para a aba _Schema Privileges_. Clique em _Add Entry_, selecione a opção _Selected schema_ e selecione o _schema_ _marvin_ no menu _drop down_, como mostra a figura abaixo. Clique _OK_;

[[images/Obtencao-e-Execucao-do-Codigo-criacao-do-banco-03.png]]

6. Por fim, clique no botão _Select "ALL"_ para que todos os privilégios exceto _GRANT OPTION_ (que não é necessário) sejam dados ao usuário _marvin_ em relação ao _schema_ _marvin_, como mostra a figura abaixo. Clique _Apply_ para concluir;

[[images/Obtencao-e-Execucao-do-Codigo-criacao-do-banco-04.png]]

7. Banco de dados (digo, _schema_) criado, falta configurar seu acesso por parte do WildFly. No Eclipse, abra a visão _Servers_ e, abaixo do servidor WildFly ali configurado, abra o arquivo _Filesets > Configuration File > standalone.xml_, assegurando-se que o servidor esteja parado antes de abrir o arquivo (não se deve editar a configuração do WildFly com ele em execução). Usando a aba _Source_, localize a _tag_ `<datasources>` e adicione uma nova fonte de dados para o Marvin:

    ```xml
    <datasource jta="true" jndi-name="java:jboss/datasources/marvin" pool-name="marvinPool" enabled="true" use-java-context="true">
        <connection-url>jdbc:mysql://localhost:3306/marvin</connection-url>
        <driver>mysql</driver>
        <security>
            <user-name>marvin</user-name>
            <password>marvin</password>
        </security>
    </datasource>
    ```

8. O Marvin utiliza também o [JAAS](https://docs.oracle.com/javase/7/docs/technotes/guides/security/jaas/JAASRefGuide.html) (_Java Authentication and Authorization Services_) como _framework_ de segurança. Portanto, é preciso configurar também o domínio de segurança do Marvin no _standalone.xml_. Localize a _tag_ `<subsystem xmlns="urn:jboss:domain:security:2.0">` e adicione, dentro da _tag_ `<security-domains>` o seguinte:

    ```xml
    <security-domain name="marvin">
        <authentication>
            <login-module code="Database" flag="required">
                <module-option name="dsJndiName" value="java:jboss/datasources/marvin"/>
                <module-option name="principalsQuery" value="select password from Academic where email=?"/>
                <module-option name="rolesQuery" value="select r.name, 'Roles' from Role r inner join Academic_Role ar on r.id = ar.roles_id inner join Academic a on ar.Academic_id = a.id where email=?"/>
                <module-option name="hashAlgorithm" value="MD5"/>
                <module-option name="hashEncoding" value="base64"/>
                <module-option name="hashUserPassword" value="true"/>
            </login-module>
        </authentication>
    </security-domain>
     ```

9. Apesar de não obrigatório, sugiro aproveitar que o _standalone.xml_ está aberto e configurar pra receber mensagens de _logging_ completas do Marvin. Para isso, localize a _tag_ `<subsystem xmlns="urn:jboss:domain:logging:8.0">` e, abaixo dela, logo antes de `<root-logger>`, adicione mais um _logger_:

    ```xml
    <logger category="br.ufes.informatica.marvin">
        <level name="DEBUG"/>
    </logger>
    ```

10. Salve o arquivo _standalone.xml_ e, voltando à aba _Servers_, clique com o botão direito no servidor WildFly e escolha a opção _Add and Remove_, jogue o _marvin_ do lado esquerdo (_Available_) para o lado direito (_Configured_) e clique _Finish_;

11. Finalmente, execute o servidor WildFly. Se tudo deu certo, você deve ver várias mensagens relacionadas ao Marvin na visão _Console_, mas a que indica que tudo funcionou bem é que a aplicação foi implantada:

    ```
    INFO  [org.jboss.as.server] (ServerService Thread Pool -- 45) WFLYSRV0010: Deployed "marvin.war" (runtime-name : "marvin.war")
    ```

12. Abra http://localhost:8080/marvin/ em seu navegador e você deverá ver a tela inicial do sistema, como na figura abaixo (você pode também voltar ao MySQL Workbench pra ver que as tabelas do _schema_ _marvin_ foram criadas automaticamente):

[[images/Obtencao-e-Execucao-do-Codigo-marvin-start.png]]

13. Clique em _Install System_ para cadastrar o administrador (pode usar seus próprios dados na instalação da sua máquina) e as configurações da instituição (_Institution acronym:_ `UFES`; _SMTP Server_: `mail.inf.ufes.br`; _SMTP Port_: `465`; _SMTP Username_: `marvin@inf.ufes.br`; _SMTP Password_: pergunte ao coordenador do projeto -- ou então [use seu e-mail pessoal](https://www.siteground.com/kb/google_free_smtp_server/)). Se tudo der certo, você será redirecionado para a página de login, como na figura abaixo, e poderá começar a usar o Marvin.

[[images/Obtencao-e-Execucao-do-Codigo-marvin-login.png]]

Fique à vontade para explorar o Marvin e utilizar as funcionalidades existentes. Lembre-se, no entanto, que algumas funcionalidades, como o cadastro de novos acadêmicos, envia e-mails para as pessoas, portanto cuidado ao usar o e-mail de outras pessoas nos cadastros! Lembre-se também que o Marvin é um projeto em desenvolvimento e, portanto, pode ter algumas [questões (issues)](https://github.com/dwws-ufes/marvin/issues) em aberto.

A partir de agora você pode adicionar e modificar código no Marvin. Porém, antes de fazê-lo, continue lendo este manual para aprender sobre a arquitetura do sistema, convenções de código, fluxo do controle de versão (criação de ramos para desenvolvimento colaborativo organizado), escrita de testes, etc.


:arrow_right: [Implementação: arquitetura e organização do projeto](Manual-do-Desenvolvedor-–-Arquitetura-e-Organização-do-Projeto)

:arrow_up: [Voltar ao índice](Manual-do-Desenvolvedor)
