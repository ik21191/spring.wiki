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