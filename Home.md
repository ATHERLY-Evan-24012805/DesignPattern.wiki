# <u>Singleton</u> :
## Probleme que *Singleton* cherche à resoudre : 
Le **singleton** éxiste pour répondre à deux problèmes courant dans la conception d'une application. Le premier est de s'assurer qu'il ne puisse exister qu'une seul instance d'une classe tout au long du cycle de vie de l'execution. Le second est d'assurer un accès à cette instance par toutes les classes dependantes. 
<br>

Pour ce faire, il faut que le constructeur de cette classe soit privé de sorte à ce qu'on puisse créer l'instance uniquement depuis sa propre classe, cette classe est ensuite stocké dans une variable static du type de la classe de sorte a s'assurer qu'elle ne change pas.
On peut se retrouver à en avoir besoin lors de lien partager vers une même resource; par exmeple une base de données ou un fichier commun. On garantie qu'il n'existe qu'un seul accès vers la base de données par exemple. 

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
