# <u>Singleton</u> :
## Probleme que *Singleton* cherche à resoudre : 
Le **singleton** éxiste pour répondre à deux problèmes courant dans la conception d'une application. Le premier est de s'assurer qu'il ne puisse exister qu'une seul instance d'une classe tout au long du cycle de vie de l'execution. Le second est d'assurer un accès à cette instance par toutes les classes dependantes. 
<br>

Pour ce faire, il faut que le constructeur de cette classe soit privé de sorte à ce qu'on puisse créer l'instance uniquement depuis sa propre classe, cette classe est ensuite stocké dans une variable static du type de la classe de sorte a s'assurer qu'elle ne change pas.
On peut se retrouver à en avoir besoin lors de lien partager vers une même resource; par exmeple une base de données ou un fichier commun. On garantie qu'il n'existe qu'un seul accès vers la base de données par exemple. 

## Principe : 

Pour résoudre ces problèmes, le singleton utilise plusieurs principes :

- Le constructeur est privé ce qui signifie que de nouvelles intances ne peuvent pas être crées cela empêche toute création non controlée et empêche new Singleton() d'être appelé de l'extérieur.

- Une seule instance statique est crée. Cette instance statique agit comme un point de référence global, elle représente l'unique emplacement mémoire utilisable pour l'objet

- Seule la classe elle même peut créer son instance. Étant donné que le constructeur est privé et que l’instance est stockée dans un champ statique interne, la création de l’objet est strictement sous le contrôle de la classe

- La logique de contrôle est centralisée dans getInstance(). C’est cette méthode d’accès qui garantit l’unicité. 
Si getInstance() == null, on crée un objet et on l''enregistre.
Sinon elle renvoie l'instance déjà existante.


Dans les applications utilisant le multi threading, il faut prendre des précautions. Si 2 threads exécutent en même temps la méthode de création, il faut s'assurer qu'un seul objet sera crée. Pour vérifier cela, on peut : 


## Implementation(Java) et pseudo-code:
```
declaration publique class Single {

    variable static type Single = null;

    contructeur privé de signal(attribut1){
         Si l'intance n'existe pas 
             attribut_interne = attribut1;
         Sinon:
             renvoyer la variable static Single 

```
## Exemple concret en java: 


```java
public class Single(){

   private static Single var = null;
   private String name;

   private Single(name){
       this.name=name;   
   }    

   public static Single getInstance(String name){
       if(Single.var == null){
           var = new Single(name);
       }
       return var; 
   
}  
```
