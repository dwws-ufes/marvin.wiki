Resolvidas as [ferramentas de gerência de projeto](Manual-do-Desenvolvedor-–-Slack), passamos às ferramentas de desenvolvimento. A tabela abaixo resume as ferramentas que devem ser instaladas e suas respectivas versões homologadas para o projeto, com link para o donwload:

Tecnologia          | Ferramenta             | Versão  | Download
------------------- | ---------------------- | ------- | -------------------------------------------------
SDK Java            | OpenJDK                | 13      | [jdk.java.net](https://jdk.java.net/archive/)
IDE                 | Eclipse                | 2020-03 | [eclipse.org](https://www.eclipse.org/downloads/)
Banco de Dados      | MySQL Community Server | 8.0     | [dev.mysql.com](https://dev.mysql.com/downloads/mysql/)
Front-end do BD     | MySQL Workbench        | 8.0     | [dev.mysql.com](http://dev.mysql.com/downloads/tools/workbench/)
Driver JDBC         | MySQL Connector/J      | 8.0     | [dev.mysql.com](http://dev.mysql.com/downloads/connector/j/)
Servidor Jakarta EE | WildFly                | 19.1    | [wildfly.org](https://wildfly.org/downloads/)

A seguir, detalhamos algumas instruções de instalação das ferramentas listadas acima.


## OpenJDK 13

A recomendação é a utilização da versão livre do _Java Development Kit_, o [OpenJDK](https://openjdk.java.net). Isso se dá porque desde a versão 11 do Java, há uma [armadilha legal na instalação do Java](https://blog.joda.org/2018/09/do-not-fall-into-oracles-java-11-trap.html) quando usada a versão mais fácil de instalar, [obtida no site da Oracle](http://www.oracle.com/technetwork/java/javase/downloads/). Apesar de aparentemente a armadilha não afetar o desenvolvimento do Marvin, por ser um projeto sem fins lucrativos, melhor evitar se possível.

A desvantagem é que a instalação pode ser mais complicada, pois o que é disponibilizado para download é um arquivo compactado e não um instalador como na versão da Oracle. Seguem algumas sugestões para diferentes sistemas operacionais (eu testei apenas no MacOS, caso você teste em outro sistema por favor contribua com o manual!):

* Linux: usando o APT, você pode seguir os passos [deste tutorial para o OpenJDK 13](https://installvirtual.com/how-to-install-openjdk-13-on-ubuntu-19/) no Ubuntu. Há também um [tutorial que usa o JDK Zulu](https://www.linuxuprising.com/2019/04/install-latest-openjdk-12-11-or-8-in.html), da [Azul](https://www.azul.com/products/zulu-enterprise/), que segundo eles é livre e gratuita, pra Ubuntu, Debian ou RHEL;
* MacOS: usando o [Homebrew](https://brew.sh) (recomendado), você pode seguir os passos [deste tutorial para o OpenJDK 13](https://installvirtual.com/how-to-install-openjdk-13-on-mac-using-brew/). Caso não tenha nem queira instalar o Homebrew, há um [outro tutorial](https://installvirtual.com/how-to-install-openjdk-13-on-mac/) para instalação manual;
* Windows: uma [resposta no Stack Overflow](https://stackoverflow.com/a/52531093/361343) inclui os passos para instalação do OpenJDK em sua versão 11, que pode ser adaptado para a versão 13.

Além disso, vale notar que apesar do Java 14 já ter sido lançado, homologamos a versão 13 pois, aparentemente, [o WildFly não é compatível com Java 14](https://jira.jboss.org/projects/WFCORE/issues/WFCORE-4282) e a execução do Marvin neste ambiente estava causando erros relacionados a uma classe _deprecated_ que o Java 14 removeu e o WildFly continua usando.

**Se você já tem um JDK instalado:** não tem problema ter vários JDKs instalados no mesmo computador. No Eclipse, por exemplo, é possível registrar todos os JDKs instalados e escolher qual deles quer usar em cada projeto. Instale o OpenJDK 13 para usar com o Marvin.


## Eclipse 2020-03

O Eclipse é disponibilizado na forma de um instalador que permite a instalação de diversas composições da IDE (para Java, [Jakarta EE](https://jakarta.ee/about/), C/C++, etc.). Selecione e instale a composição _Eclipse IDE for Enterprise Java Developers_.

**Se você já tem o Eclipse instalado:** se for outra versão, pode instalar também a versão 2020-03 e ter várias versões do Eclipse instaladas (basta que apontem para _workspaces_ diferentes quando executadas). Se for a versão 2020-03 mas não a composição _for Enterprise Java Developers_, basta ir ao _Eclipse Marketplace_ (como nas instruções abaixo), procurar por _Web Tools Platform_ e instalar este componente.

Ao executar o Eclipse pela primeira vez, instale a extensão que permite que o servidor de aplicações WildFly seja controlado de dentro do Eclipse, o [JBoss Tools](https://marketplace.eclipse.org/content/jboss-tools):

1. No Eclipse, clique em _Help > Eclipse Marketplace_;
2. Procure por _JBoss Tools_;
3. Clique em seu botão _Install_ e siga o fluxo até o componente ser instalado e o Eclipse reiniciado.


## MySQL 8.0

O servidor MySQL e o MySQL Workbench possuem assistente de instalação para Windows e MacOS. Estão disponíveis também para instalação no Ubuntu/Debian Linux via [repositório APT](https://linuxhint.com/install_mysql_workbench_ubuntu/). Já o driver MySQL (Connector/J) pode ser obtido apenas como um arquivo compactado (escolha a opção _Platform Independent_) e descompactado em alguma pasta do seu computador.

**Se você já tem o MySQL instalado:** muito provavelmente o Marvin irá funcionar com outras versões do servidor MySQL e as instruções que envolvam o MySQL Workbench neste manual podem ser adaptadas, fique à vontade para testar. Caso resolva atualizar o MySQL em sua máquina, recomenda-se antes exportar (`mysqldump`) todas as suas bases de dados. No MacOS, por exemplo, ao instalar uma versão nova do servidor ele deixa de acessar os bancos de dados da versão antiga (ainda ficam no disco, mas não são facilmente recuperáveis, é mais fácil fazer backup antes).


## WildFly 19.1

O WildFly em si é obtido num arquivo compactado (`.zip` ou `.tar.gz`) e precisa apenas ser descompactado. Sugere-se apenas (quase que por superstição) que o caminho desta pasta não possua espaços ou caracteres acentuados. 

**Se você já tem o WildFly instalado:** ainda que o Marvin funcione em versões anteriores do WildFly, recomenda-se usar a versão homologada. É possível ter vários servidores WildFly instalados na máquina e integrados ao Eclipse (vide instruções abaixo). Ao obter o Marvin dentro do Eclipse, associe-o ao WildFly 19.

Em seguida, podemos já integrá-lo ao Eclipse para poder executá-lo:

1. No Eclipse, abra a visão _Servers_ (se não estiver visível, clique em _Window > Show View_ e procure por ela);

2. Clique no link _"No servers are available. Click this link to create a new server..."_ caso a visão _Servers_ esteja vazia. Como alternativa, clique com o botão direito em um espaço em branco desta visão e selecione _New > Server_;

3. Procure a pasta _JBoss Community_, selecione _WildFly 19_ e clique em _Next_ duas vezes;

4. Na última tela, clique no botão _Browse_ do campo _Home Directory_ e aponte para o diretório do WildFly que você acabou de descompactar;

5. Nesta mesma tela, no campo _Runtime JRE_, assegure-se que o _Execution Environment_ escolhido é o _JavaSE-13_ e clique _Finish_.

Para testar se tudo deu certo, selecione o _WildFly 19_ que vai aparecer na visão _Servers_ e clique no botão "play" (:arrow_forward:) verde ou clique com o botão direito e selecione _Start_ para iniciar o servidor. A visão _Console_ do Eclipse deve exibir uma série de mensagens de log, terminando com linhas parecidas com estas abaixo:

```
INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0060: Http management interface listening on http://127.0.0.1:9990/management
INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0051: Admin console listening on http://127.0.0.1:9990
INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0025: WildFly Full 19.1.0.Final (WildFly Core 11.1.1.Final) started in 5100ms - Started 316 of 582 services (374 services are lazy, passive or on-demand)
```

Abra um navegador e acesse o endereço http://localhost:8080/ e você deverá ver a mensagem de boas-vindas do WildFly. Retorne à visão _Servers_ e interrompa o servidor (botão "stop" :stop_button: vermelho ou clique-direito e _Stop_).

Na sequência, integre o WildFly também com o MySQL (nas instruções, considere que `$WILDFLY_HOME` representa o diretório do WildFly no seu computador):

1. Na pasta `$WILDFLY_HOME/modules`, crie a seguinte estrutura de diretórios: `com/mysql/main` (estamos usando `/` para separar subdiretórios, usuários de Windows troquem para `\`);

2. Localize o arquivo `mysql-connector-java-8.0.20.jar` na pasta descompactada do MySQL Connector/J e copie-o para a pasta recém criada `$WILDFLY_HOME/modules/com/mysql/main` (ajuste o número de versão se necessário);

3. Ainda em `$WILDFLY_HOME/modules/com/mysql/main`, crie um arquivo chamado `module.xml` com o seguinte conteúdo (novamente, ajuste o número de versão se necessário):
	
	```xml
	<?xml version="1.0" encoding="UTF-8"?>
	<module xmlns="urn:jboss:module:1.1" name="com.mysql">
		<resources>
			<resource-root path="mysql-connector-java-8.0.20.jar"/>
		</resources>
		<dependencies>
			<module name="javax.api"/>
		</dependencies>
	</module>
	```
	
4. No Eclipse, abra a visão _Servers_ e garanta que o WildFly não está executando. Então, procure por _WildFly 19/Filesets/Configuration File/standalone.xml_ e abra este arquivo. Usando a aba _Source_ no editor, procure pela tag `<subsystem xmlns="urn:jboss:domain:datasources:5.0">`. Dentro desta tag, localize `<datasources>` e então `<drivers>`. Dentro da tag `<drivers>` (**acima ou abaixo do driver H2** que já está lá, tanto faz) adicione a configuração do driver do MySQL:

	```xml
	<driver name="mysql" module="com.mysql">
		<driver-class>com.mysql.cj.jdbc.Driver</driver-class>
	</driver>
	```

Para testar se tudo deu certo, feche o arquivo de configuração e inicie o WildFly novamente. Caso esteja tudo certo, na visão _Console_ não haverá nenhum erro e mensagens similares a estas serão exibidas:

```
INFO  [org.jboss.as.connector.subsystems.datasources] (ServerService Thread Pool -- 44) WFLYJCA0005: Deploying non-JDBC-compliant driver class com.mysql.cj.jdbc.Driver (version 8.0)
INFO  [org.jboss.as.connector.deployers.jdbc] (MSC service thread 1-3) WFLYJCA0018: Started Driver service with driver-name = mysql
```

(Se estiver curioso porque o log reporta que o driver do MySQL não é compatível com JDBC, leia [este post no Stack Overflow](https://stackoverflow.com/questions/15991364/jboss-deploying-non-jdbc-compliant-driver-class-com-mysql-jdbc-driver). Não se preocupe que ainda assim vai funcionar.)

Instalados (e configurados) o JDK, o Eclipse, o MySQL e o WildFly, já é possível obter o código do Marvin e executá-lo em sua máquina local. No entanto, sugerimos antes disso a realização de um exercício para que você possa se familiarizar com o JButler, uma biblioteca de componentes usada pelo Marvin, bem como a arquitetura proposta e as tecnologias Jakarta EE utilizadas. Veja na sequência.

:arrow_right: [Exercício para familiarizar-se com o JButler](Manual-do-Desenvolvedor-–-Exercício-JButler)

:arrow_up: [Voltar ao índice](Manual-do-Desenvolvedor)
