Para começar a contribuir com código para o Marvin, é preciso em primeiro lugar entender sua arquitetura e conhecer as convenções de código a serem respeitadas. Por fim, falamos também sobre a organização do projeto Marvin no Eclipse.


## Arquitetura do Marvin

A arquitetura do Marvin é muito ligada à [arquitetura do JButler](https://github.com/dwws-ufes/jbutler/wiki/Tutorial04), vista no [exercício JButler](Manual-do-Desenvolvedor-–-Exercício-JButler) incluído neste manual.

Em primeiro lugar todo o código do Marvin encontra-se abaixo do pacote `br.ufes.informatica.marvin`. A partir deste pacote, são definidos pacotes que representam os módulos do Marvin. A figura abaixo mostra os módulos que já haviam sido criados no momento que esta página do manual foi escrita (você pode ver essa pasta [clicando aqui](https://github.com/dwws-ufes/marvin/tree/master/src/main/java/br/ufes/informatica/marvin)):

[[images/Manual-do-Desenvolvedor-–-Arquitetura-e-Convencoes-de-Codigo-modulos.png]]

São eles:

* `admin`: inclui funcionalidades restritas ao administrador do sistema (tipo usuário _root_);
* `core`: inclui as funcionalidades do núcleo do sistema, como _login_/_logout_, criar/editar uma conta, mudar senha, etc.;
* `people`: inclui classes de domínio genéricas para representação de pessoas (apenas domínio e persistência);
* `research`: inclui funcionalidades gerais relacionadas a atividades de pesquisa, como importação de dados de currículo Lattes e geração de arquivos de bibliografia com base nesta importação. Fora os módulos de núcleo, este pode ser considerado o primeiro módulo do Marvin, caso você queira se espelhar para criar um novo módulo.

Cada módulo é então subdividido em cinco pacotes, organizados em três camadas: apresentação (visão e controle), lógica de negócio (aplicação e domínio) e acesso a dados (persistência). A figura abaixo ([adaptada do JButler](https://github.com/dwws-ufes/jbutler/wiki/Tutorial04)) ilustra esta arquitetura e indica os componentes que estão presentes em cada pacote, bem como a atuação das tecnologias [Jakarta EE](https://jakarta.ee/about/) envolvidas:

[[images/Manual-do-Desenvolvedor-–-Arquitetura-e-Convencoes-de-Codigo-arquitetura-e-tecnologias.png]]

Para explicar em mais detalhes como os diversos componentes se conectam, formando a arquitetura acima, vamos usar como exemplo o módulo `core` e a funcionalidade de troca de senha (_Change Password_). A figura abaixo mostra os módulos do Marvin no projeto Eclipse e as subdivisões do módulo `core` em pacotes (note que há um pacote não mencionado acima, `exceptions`, vamos explicá-lo mais adiante):

[[images/Manual-do-Desenvolvedor-–-Arquitetura-e-Convencoes-de-Codigo-pacotes.png]]

Geralmente começamos a implementação pelas classes que representam o domínio do problema, ou seja, o pacote `domain`. Na funcionalidade de troca de senha, a classe de domínio envolvida é a classe `Academic` [:link:](https://github.com/dwws-ufes/marvin/blob/031fb56fdcbda520883dea0008c4123d6d5499b5/src/main/java/br/ufes/informatica/marvin/core/domain/Academic.java), que representa um usuário do sistema (**Nota:** nos exemplos de código abaixo não incluiremos os _imports_ e removeremos também partes não relevantes do código, indicado por `/* ... */` ao final da classe):

```java
package br.ufes.informatica.marvin.core.domain;

@Entity
public class Academic extends Person {
	/** Electronic address, which also serves as username for identification. */
	@Basic
	@NotNull
	@Size(max = 100)
	private String email;

	/** The password, which identifies the user. */
	@Basic
	@Size(max = 32)
	private String password;

	/** The code that has to be provided in order to reset an academic's password. */
	@Basic
	@Size(max = 40)
	private String passwordCode;

    /* ... */
}
```

Conforme a arquitetura mostrada anteriormente, as classes do pacote `domain` são _Entities_ (vide a anotação `@Entity` na classe `Academic`), ou seja, classes que possuem mapeamento objeto/relacional para que o **JPA** possa efetuar sua persistência. Usuários (acadêmicos) no Marvin se identificam por e-mail (`email`) e senha (`password`) e utilizam o atributo `passwordCode` na funcionalidade de troca de senha. É importante ressaltar que `Academic` herda de `Person`, que herda de `PersistentObjectSupport` do JButler, sobre o qual você já deve ter aprendido quando fez o [exercício JButler](Manual-do-Desenvolvedor-–-Exercício-JButler) incluído neste manual.

Para cada classe de domínio que precisarmos efetuar operações de persistência em nossa lógica de negócios, criaremos um DAO, ou _Data Access Object_. No Marvin, DAOs são _Stateless Enterprise Java Beans (EJB)_ compostos por uma interface local (acessível apenas pelo próprio código do Marvin) e uma implementação. Seguindo, então, para o pacote `persistence` do módulo `core`, temos a interface `AcademicDAO` [:link:](https://github.com/dwws-ufes/marvin/blob/031fb56fdcbda520883dea0008c4123d6d5499b5/src/main/java/br/ufes/informatica/marvin/core/persistence/AcademicDAO.java):

```java
package br.ufes.informatica.marvin.core.persistence;

@Local
public interface AcademicDAO extends BaseDAO<Academic> {
	Academic retrieveByEmail(String email) throws PersistentObjectNotFoundException, MultiplePersistentObjectsFoundException;

	Academic retrieveByPasswordCode(String passwordCode) throws PersistentObjectNotFoundException, MultiplePersistentObjectsFoundException;

    /* ... */
}
```

 E temos também a classe `AcademicJPADAO` [:link:](https://github.com/dwws-ufes/marvin/blob/031fb56fdcbda520883dea0008c4123d6d5499b5/src/main/java/br/ufes/informatica/marvin/core/persistence/AcademicJPADAO.java):

```java
package br.ufes.informatica.marvin.core.persistence;

@Stateless
public class AcademicJPADAO extends BaseJPADAO<Academic> implements AcademicDAO {
	/** The application's persistent context provided by the application server. */
	@PersistenceContext
	private EntityManager entityManager;

	@Override
	protected EntityManager getEntityManager() {
		return entityManager;
	}

	@Override
	protected List<Order> getOrderList(CriteriaBuilder cb, Root<Academic> root) {
		// Orders by name.
		List<Order> orderList = new ArrayList<Order>();
		orderList.add(cb.asc(root.get(Person_.name)));
		return orderList;
	}

	@Override
	public Academic retrieveByEmail(String email) throws PersistentObjectNotFoundException, MultiplePersistentObjectsFoundException {
		logger.log(Level.FINE, "Retrieving the academic whose e-mail is \"{0}\"...", email);

		// Constructs the query over the Academic class.
		CriteriaBuilder cb = entityManager.getCriteriaBuilder();
		CriteriaQuery<Academic> cq = cb.createQuery(Academic.class);
		Root<Academic> root = cq.from(Academic.class);

		// Filters the query with the email.
		cq.where(cb.equal(root.get(Academic_.email), email));
		Academic result = executeSingleResultQuery(cq, email);
		logger.log(Level.INFO, "Retrieve academic by the email \"{0}\" returned \"{1}\"", new Object[] { email, result });
		return result;
    }
    
	@Override
	public Academic retrieveByPasswordCode(String passwordCode) throws PersistentObjectNotFoundException, MultiplePersistentObjectsFoundException {
		logger.log(Level.FINE, "Retrieving the academic whose password code is \"{0}\"...", passwordCode);

		// Constructs the query over the Academic class.
		CriteriaBuilder cb = entityManager.getCriteriaBuilder();
		CriteriaQuery<Academic> cq = cb.createQuery(Academic.class);
		Root<Academic> root = cq.from(Academic.class);

		// Filters the query with the email.
		cq.where(cb.equal(root.get(Academic_.passwordCode), passwordCode));
		Academic result = executeSingleResultQuery(cq, passwordCode);
		logger.log(Level.INFO, "Retrieve academic by the password code \"{0}\" returned \"{1}\"", new Object[] { passwordCode, result });
		return result;
	}
}
```

(Em construção)


## Convenções de código

(Em construção)


## Organização do projeto

(Em construção)


:arrow_right: [Implementação: fluxo de controle de versão](Manual-do-Desenvolvedor-–-Fluxo-de-Controle-de-Versão)

:arrow_up: [Voltar ao índice](Manual-do-Desenvolvedor)
