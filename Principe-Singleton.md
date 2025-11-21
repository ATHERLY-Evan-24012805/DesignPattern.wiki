Pour résoudre ces problèmes, le singleton utilise plusieurs principes :

- Le constructeur est privé ce qui signifie que de nouvelles intances ne peuvent pas être crées cela empêche toute création non controlée et empêche new Singleton() d'être appelé de l'extérieur.

- Une seule instance statique est crée. Cette instance statique agit comme un point de référence global, elle représente l'unique emplacement mémoire utilisable pour l'objet

- Seule la classe elle même peut créer son instance. Étant donné que le constructeur est privé et que l’instance est stockée dans un champ statique interne, la création de l’objet est strictement sous le contrôle de la classe

- La logique de contrôle est centralisée dans getInstance(). C’est cette méthode d’accès qui garantit l’unicité. 
Si getInstance() == null, on crée un objet et on l''enregistre.
Sinon elle renvoie l'instance déjà existante.




Dans les applications utilisant le multi threading, il faut prendre des précautions. Si 2 threads exécutent en même temps la méthode de création, il faut s'assurer qu'un seul objet sera crée. Pour vérifier cela, on peut : 
