**Persistence Context and Entity Manager**

The Persistence Context and the Entity Manager are two core concepts of the Java Persistence API (JPA). In short:

The Persistence Context is responsible for JPA entity management: When an application loads an entity from the database, the entity is in fact stored in the Persistence Context, so the entity becomes managed by the Persistence Context. Any further change made over that same entity will be monitored by the Persistence Context.

The Persistence Context will also flush changed entities to the database when appropriate. When a transaction commits, the associated Persistence Context will also flush any eventual pending changes to the Database. These are some of the operations that are handled by the Persistence Context.

The Entity Manager is an interface for the application to interact with the Persistence Context.
There are two distinct types of Persistence Context: Container Managed and Application Managed.

The Container Managed Persistence Context - as the name states - is managed by the enterprise container. The container is responsible for Persistence Context injection into enterprise components, and is also responsible for its disposal at the end of the current transaction.

The Application Managed Persistence Context is managed by the application: The application is responsible for Persistence Context creation and disposal. The application is also required to ensure that the application created Persistence Context is aware of any eventual ongoing transaction.

In the next sections we will see how these two distinct types of Persistence Context interact with the available types of Transaction Management: JTA and Resource Local.


1. Entities are managed by **javax.persistence.EntityManager** instance using persistence context.
2. Each **EntityManager **instance is associated with a **persistence context**.
3. Within the **persistence context**, the entity instances and their lifecycle are managed.
4. **Persistence context** defines a scope under which particular entity instances are created, persisted, and removed.
5. A **persistence context** is like a cache which contains a set of persistent entities , So once the transaction is finished, all persistent objects are detached from the **EntityManager**'s persistence context and are no longer managed.

https://www.logicbig.com/tutorials/java-ee-tutorial/jpa/entity-context.html

https://techrocking.com/jpa-entity-life-cycle-and-persistence-context/

https://www.objectdb.com/java/jpa/persistence/managed#The_Persistence_Context

https://dzone.com/articles/jpa-entitymanagerfactory-interface-with-example

https://github.com/ik21191/spring/commit/d52f7c9061796db91cc494ce38dc1b855ac497f0

### Optimistic Lock:
#### JPA:
https://arnoldgalovics.com/pessimistic-locking-in-jpa-hibernate/ <BR/>
https://www.objectdb.com/java/jpa/persistence/lock <BR/>
https://www.logicbig.com/tutorials/java-ee-tutorial/jpa/pessimistic-lock.html
#### Hibernate:
https://www.baeldung.com/jpa-optimistic-locking

## Spring Transaction Management:
https://emrealtun5444.medium.com/spring-framework-transaction-management-d0e7b3c424ad<br/>
https://www.marcobehler.com/guides/spring-transaction-management-transactional-in-depth<br/>
https://dzone.com/articles/bountyspring-transactional-management<br/>
**Step by Step configuration :** https://www.netjstech.com/2018/08/transaction-management-in-spring.html

## Transaction Propagation:
https://www.techgeeknext.com/spring-boot/spring-boot-transaction-propagation