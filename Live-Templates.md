### Live Templates

I have added three template groups, listed below
  - [JavaEE](#javaEE)
  - [Java](#java)
  - [Testing](#testing)

### JavaEE

#### Abbreviation `entity` <br>
```
@javax.persistence.Entity
public class $entity$ {

    @javax.persistence.Id
    @javax.persistence.GeneratedValue
    private java.lang.Long $id$;

    public $entity$() {}

   public java.lang.Long get$id$() {
        return $id$;
    }

    public void set$id$(java.lang.Long $id$) {
        this.$id$ = $id$;
    }
    
}
```

#### Abbreviation `ejb` <br>
```
@javax.ejb.Stateless
public class $service${

  @javax.inject.Inject
  private javax.persistence.EntityManager entityManager;

  @javax.inject.Inject
  private $repository$ $repositoryName$;

  public java.util.List<$entityName$> find$entityName$All() {
    java.util.Optional<List<$entityName$>> $entityNameAll$ = $repositoryName$.$findMethod$();
    return $entityNameAll$.orElseGet(ArrayList::new);
  }

  public $entityName$ find$entityName$ById(Long $entityName$Id) {
    java.util.Optional<$entityName$> $entityNameOne$ = $repositoryName$.$findMethodId$();
    return $entityNameOne$.orElseThrow(IllegalArgumentException::new);
  }

  $END$
  
}
```
#### Abbreviation `repo` <br>
```
@org.apache.deltaspike.data.api.Repository
@javax.enterprise.context.ApplicationScoped
public abstract class $repoName$ implements org.apache.deltaspike.data.api.EntityRepository<$repoEntity$, Long>, org.apache.deltaspike.data.api.EntityManagerDelegate<$repoEntity$> {
  
  @javax.inject.Inject
  private javax.persistence.EntityManager em;

  public java.util.Optional<java.util.List<$repoEntity$>> findAll$repoEntity$s(String status) {
    java.util.List<$repoEntity$> $repoEntityList$ = em.createQuery("select DISTINCT(t)" 
            + " from $repoEntity$ t"
            + " where t.status = :status",
        $repoEntity$.class)
        .setParameter("status", status)
        .getResultList();
    return java.util.Optional.ofNullable($repoEntityList$);
  }
  
  public java.util.Optional<$repoEntity$> find$repoEntity$ById(Long $repoEntity$Id,String status) {
    $repoEntity$ $repoEntityVar$ = em.createQuery("select DISTINCT(t)" 
              + " from $repoEntity$ t" 
              + " where t.$entityId$ = :id and t.status = :status",
          $repoEntity$.class)
          .setParameter("id", $repoEntity$Id)
          .setParameter("status", status)
          .getSingleResult();
    return java.util.Optional.ofNullable($repoEntityVar$);
  }
  $END$
}
```

#### Abbreviation `bean` <br>
```
@javax.faces.bean.ViewScoped
@javax.inject.Named(value="bean")
public class $name$Bean implements java.io.Serializable {

    private static final long serialVersionUID = 1715935052239888761L;
    $END$
}
```

***

### Java
#### Abbreviation `pv` <br>
```
public void $name$() {
    $END$
}
```

***

### Testing

#### Abbreviation `test` <br>
```
@Test
public void $name$() {
    $END$
}
```

#### Abbreviation `after` <br>
```
@org.junit.After
public void $name$() {
    $END$
}
```

#### Abbreviation `before` <br>
```
@Before
public void $name$() {
    $END$
}
```