Welcome to the BasicSpringBatch wiki!

https://dzone.com/articles/chunk-oriented-processing

https://docs.spring.io/spring-batch/1.0.x/spring-batch-docs/reference/html/spring-batch-infrastructure.html

http://www.mkyong.com/tutorials/spring-batch-tutorial/

http://www.desynit.com/dev-zone/java/spring-batch-lists-of-lists-and-how-to-read-them/

criteria builder

http://www.objectdb.com/java/jpa/query/criteria

https://www.programcreek.com/java-api-examples/javax.persistence.criteria.CriteriaBuilder

https://docs.oracle.com/cd/E19226-01/820-7627/gjitv/index.html

Example 22–19 Using Compound Predicates in Queries

CriteriaQuery<Pet> cq = cb.createQuery(Pet.class);

Metamodel m = em.getMetamodel();

EntityType<Pet> Pet_ = m.entity(Pet.class);

Root<Pet> pet = cq.from(Pet.class);

cq.where(cb.equal(pet.get(Pet_.name), "Fido")

    .and(cb.equal(pet.get(Pet_.color), "brown");

