Neste ponto do manual, você deve estar finalmente pronto para obter o código do Marvin no seu computador e executá-lo, para enfim poder também trabalhar no projeto. Fazer isso vai envolver três passos: (i) configurar o Git e estar autorizado para manipular o repositório do Marvin; (ii) utilizar o Git no Eclipse para obter o código; (iii) criar o banco de dados, configurá-lo no WildFly e executar o Marvin.


## Configuração do Git

Ainda que seja óbvio, visto que este manual está hospedado no [GitHub](https://github.com/), você precisará de uma conta no GitHub para trabalhar no Marvin. Basta se [cadastrar gratuitamente](https://github.com/join), escolhendo um nome de usuário e uma senha e indicando seu e-mail.

Além da conta GitHub, você precisará do [software git](https://git-scm.com) instalado em sua máquina. A versão do Eclipse homologada para o Marvin possui integração com o git e não precisa de nenhuma instalação a mais para uso dentro do Eclipse. Caso você também queira usar o git no terminal, você pode [instalá-lo separadamente](https://git-scm.com/downloads). E caso você queira estudar um pouco sobre o assunto, recomendo este [tutorial sobre git](https://www.vogella.com/tutorials/Git/article.html) e/ou este [tutorial sobre git no Eclipse](https://www.vogella.com/tutorials/EclipseGit/article.html).

A configuração do Git pode ser feita de dentro do Eclipse, abrindo as configurações da IDE (_Eclipse > Preferences_ ou _Window > Preferences_) e selecionando a opção _Team > Git > Configuration_. Nesta tela, escolha a aba _User Settings_. Para o Marvin, o importante é que você configure seu nome e seu e-mail, preferencialmente usando o mesmo e-mail da sua conta GitHub. Caso você já tenha configurado o git na sua máquina antes, as informações já vão aparecer nesta tela. Caso não estejam aparecendo, clique em _Add Entry_ e adicione estas informações, utilizando como chaves (_Key_), respectivamente, `user.name` e `user.email`. A figura abaixo mostra um exemplo da configuração pronta (não se preocupe com os outros dados, apenas nome e e-mail são suficientes):

[[images/DevMan-Implementation-Get-the-Code-git-Configuration.png]]

Para concluir, é preciso criar uma chave SSH na sua máquina e cadastrá-la no GitHub, para que o servidor te reconheça quando você usar o git para fazer o _download_ do projeto (`git clone`), bem como obter (`git pull`) e enviar (`git push`) código para o GitHub. O GitHub possui [documentação extensa](https://help.github.com/en/github/authenticating-to-github/about-ssh) sobre o uso de SSH para autenticação. Em resumo, o que você precisa fazer é:

1. [Verificar se já existe uma chave SSH](https://help.github.com/en/github/authenticating-to-github/checking-for-existing-ssh-keys) cadastrada em sua máquina;

2. Se não tiver, [cadastrar uma nova chave SSH](https://help.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent);

3. [Cadastrar a parte pública da sua chave SSH na sua conta GitHub](https://help.github.com/en/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account);

4. [Testar se está funcionando](https://help.github.com/en/github/authenticating-to-github/testing-your-ssh-connection).

Caso a leitura das instruções acima em inglês esteja complicada, uma busca no Google por "cadastrar chave ssh no github" traz diversos tutoriais em português que você pode experimentar.

Por fim, para ter acesso de escrita no repositório do Marvin é preciso fazer parte do [time de desenvolvedores do Marvin](https://github.com/orgs/dwws-ufes/teams/marvin/members). Para isso, entre em contato com o coordenador do projeto e informe seu nome de usuário GitHub para que ele possa adicioná-lo.


## Obtenção do Código

X


## Criação do banco e execução do Marvin

X 

:arrow_right: [Implementação: arquitetura e convenções de código](Manual-do-Desenvolvedor-–-Arquitetura-e-Convenções-de-Código)