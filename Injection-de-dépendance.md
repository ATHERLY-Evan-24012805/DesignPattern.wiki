# Injection de dépendance
## Problématique
Une classe **dépend fortement** d'autres classes qu'elle crée elle même, ce qui résulte en une difficulté de test, de modification.

```java
class Service {
    private Database database = new Database();
}
```

Dans l'exemple précédant, Service dépend fortement de Database. Afin de changer Database, il faut modifier le code de Service.

Cette structure ne permet pas l'usage de Mock, afin de tester Service il faudra utiliser une vraie base, ce qui complexifie les tests et les alourdissent.

## Principe
On **injecte** directement à la classe ses dépendances au lieu qu'elle ne les crée elle même. 

```java
class Service {
    private Database database;

    public Service (Database database){
        this.database = database;
    }
}
```

Dans l'exemple précédant, on donne dans le constructeur la database qui nous convient. On peut donc aisément modifier celle-ci sans toucher au code interne, ce qui rend la classe plus souple.
Cette nouvelle structure simplifie également les tests en permettant l'usage de Mock.

## PseudoCode

### Injection via le constructeur

```
class Service {
    dependency

    constructor(dependency) {
        this.dependency = dependency
    }

    doSomething() {
        dependency.execute()
    }
}
```

### Injection via un setter

```
class Service {
    dependency

    setDependency(dep) {
        this.dependency = dep
    }
}
```

## Code

### Injection via constructeur

```java
class Service {
    private Database database;

    public Service (Database database){
        this.database = database;
    }
}
```

### Injection via un setter

```java
class Service {
    private Database database;

    public void setDatabase(Database database) {
        this.database = database;
    }
}
```
