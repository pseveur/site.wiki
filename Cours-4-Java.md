> Java suit le paradigme de l’orienté objet, cela implique un certain nombre de principes à respecter et d’entités à définir pour organiser le code.

# Programmation Orientée Objet (POO)

La programmation orientée objet est un paradigme de programmation, qui implique que chaque objet a une identité propre, des attributs et des comportements. En java, cela correspond ainsi à des objets appartenant à des classes avec des attributs et suivent des méthodes propres à ces classes. Ainsi nous allons les définir ci-dessous.

## Classes

Une classe est un schéma pour créer des objets. Les objets sont créés à l’aide d’un constructeur défini dans la classe.  
Elle est créé par : 

* `Modif_accès class Nom_class{ contenus de la classe }`  

### Constructeur

Le constructeur renseigne les valeurs des attributs lors de la création d’un objet.  
Il possède le même nom que sa classe et est appelé par :

- `new class(éventuels paramètres)`  

Il ne possède pas de valeur de retour et il est construit dans la classe par :

- `Nom_classe(paramètres){ attribut=valeur ; ... ; }`

Il peut en exister plusieurs dans une même classe en fonction des paramètres renseignés (overloading).

En outre, Java assure un constructeur par défaut permettant de toujours créer des objets.

Création d’un objet :

L’objet est donc simplement créer à partir du constructeur par :
- `Class Nom_obj = new class(paramètre)`

Les attributs de l’objet peuvent ensuite être consultés et modifiés par des getters et setters définies plus loin ou bien directement à partir de l’objet si ils sont publiques.
Ils suivent les instructions des méthodes de la classe à laquelle ils appartiennent, que nous allons définir maintenant.

# Méthode
Une méthode est une fonction propre à un objet qui définit un comportement. Elle est appelée directement par : 
- `objet.nom_meth()`

Elle peut être appelée plusieurs fois à n’importe quel moment du programme.
Paramètres :
Les différents paramètres pouvant être renseignés dans une méthode sont utilisés dans la suite d’instructions de la méthode. Ils sont renseignés par
Type_para Valeur_para.
Type de valeur :
On a notamment : byte, short, int, long, float, double, boolean, char,…
Une variable peut être stockée dans un objet pour devenir une donnée de celui-ci, la donnée est alors indépendante des changements à postériori de la variable.
Type de retour:
Les méthodes peuvent ensuite renvoyer ou non une information, un préfix devant le nom de la méthode indique le type de retour attendu :
Void : aucun retour n’est attendu.
Type « type » : La méthode retourne une valeur de type « type », pour appeler la variable à retourner on écrit : return nom_var,
On peut différencier un retour direct qui renvoie directement un attribut :
static type nom() {return var}
ou un retour avec paramètre qui fais des opérations avec les valeurs du paramètre :
static type1 nom(type2 var2,type3 var3,…)
{instructions puis return var1+var2 par exemple}
3. Principe d’encapsulation
La POO possède plusieurs principes clefs dont le principe d’encapsulation, pour le mettre en oeuvre en java nous avons besoin de restreindre l’accès des données pour mieux l’encapsuler au sein des différents objets.
Modificateur d’accès :
Ils sont valable pour les classes mais aussi pour chacun des attributs et méthodes et en voici la liste :
public: accessible par les autres classes
4
default : accessible seulement par les classes de type similaire
protected : comme default mais les subclasses (classes filles) ont accès aux attributs
private : accessible seulement dans la classe.
Avec Le principe d’encapsulation les données d’un objet ne sont accessibles uniquement par le biais de ce-dit objet. Cela est mis en place à l’aide de getters et setters.
Getters :
getNom() sera une méthode qui retourne la valeur de la donnée d’un objet.
Elle sera définie par :
public type_var getNom(){ return this.var }
Setters :
setNom(type variable) sera une méthode qui modifie la donnée d’un objet.
Elle sera définie par :
public void setNom(tye_var var) { this.var = var }
this :
Réfère à l’objet en lui-même au sein de sa propre classe. Il est utilisé dans la définition des setters et getters par exemple.
Référence :
Toutes les données sont associées à des références. Elle renseigne l’emplacement mémoire d’une variable, d’un objet, ou d’une classe.
Mots clefs :
static est un mot-clef qui indique que la variable ou méthode est commune à tous les objets d’une classe. On accède à une variable static par class.Variable. De même pour une méthode. Pour une variable statique on la met en majuscule en général (Main est toujours statique).
final est un mot clef qui indique que la variable n’est pas modifiable.
4. Paquets
Principe
Packages, on utilise des paquets pour éviter les conflits de nom entre les classes. C’est un groupement de classes et qui peut comporter des sous-paquets. Une classe d’un paquet est appelée par import nom_paquet.nom_classe. Comme en python on peut faire import paquet.*
Exemple : JDK contient de multiples classes « basiques », Math en faisant partie.
5
La classe Math
Math possède des méthodes prédéfinies pour les maths qu’on peut appeler à l’aide de Math.nom_method. On a plusieurs méthodes comme :
abs() (valeur absolu), ceil()(arrondi supérieur sous forme de double), floor()(arrondi inferieur), max()(maximum des paramètres), min()(minimum des paramètres), pow(val,exposant)(met la valeur à l’exposant renseignée), sqrt() (racine carrée), sin(), cos()…
Exemple regroupant les notions :
Créons une classe Dog qui caractérise ses objets par leur taille et nombre de pattes. Le nombre de patte étant constant chez tous les chiens, on la déclare non modifiable à l’aide de final.
En revanche la taille dépend de l’individu et ne doit pouvoir être modifiée que par des processus précis correspondant à un vieillissement par exemple. Elle sera donc privée à la classe pour éviter des modifications incongrues notamment. Il faudra donc définir des setters et getters pour y accéder.
De plus nous pouvons ajouter une valeur inhérente à tout objet de la classe mais qui peut être modifiée, prenons un compteur du nombre d’objet de la classe Dog par exemple.
public class Dog { //nouvelle classe
//attributs
private double Taille;
public static int NOMBRE;
public final int nbr_pattes = 4;
Il faut ensuite définir le constructeur de cette classe. A chaque nouvel objet sera associé une taille correspondante et le nombre d’objet augmente de 1. On va donc faire ici appel à un setter qui sera défini plus bas.
//Constructeur
Dog(double x){
this.setTaille(x); NOMBRE++;
}
Définissons enfin les méthodes accédant à la taille. Elles sont publiques pour pouvoir être appelée dans une classe extérieure
Un setter ne renvoi rien, il modifie seulement un attribut. Il est donc toujours de type void. Un getter au contraire renvoie l’information demandée, il doit donc être du type de la variable considérée.
```java
  //Méthodes
  public void setTaille(double x) {
  this.Taille=x;
  }
  public double getTaille() {
  return this.Taille;
  }
}```
Nous avons ainsi défini une classe utilisable et pouvons tester son fonctionnement. Ainsi créons une seconde classe pour effectuer plusieurs tests.
```java
public class myDog {
public static void main(String[] args) {
// Création d'un premier objet
Dog d1 = new Dog(1.0);
//Il existe donc un objet de cette classe, NOMBRE vaut 1
System.out.println(Dog.NOMBRE);
// Création d'un second objet
Dog d2 = new Dog(2.0);
//Il existe maintenant 2 objets, NOMBRE vaut 2
System.out.println(Dog.NOMBRE);
// Modifions les paramètres d'un objet à l'aide du setter défini
d1.setTaille(2.0);
System.out.println(d1.getTaille()); //On vérifier le changement à l'aide du getter
//Les objets ont une adresse différente, il ne sont pas égaux dans un test d’égalité
System.out.println(d1 == d2);
//il faut donc définir une méthode pour comparer leur attributs
tailleégale(d1,d2);
}
public static void tailleégale(Dog x, Dog y) {
System.out.println(x.getTaille()==y.getTaille());
}
}
```
L’exécution du programme donne les résultats suivants :

Dans ce module nous avons découvert le principe de la programmation orientée objet et avons démantelé sa construction. Des classes servent de modèle à des objets : elles contiennent les différents attributs (informations pouvant appartenir aux objets) et méthodes (processus pouvant s’appliquer aux objets) et permettent ainsi de les créer via un constructeur.
Les échanges d’informations entre les classes sont ensuite plus ou moins restreints en fonction des usages voulus selon le principe d’encapsulation.


***

# Lexique
## Concepts
|**Concept**|**Signification**|
|-|-|
|Attributs |donnée d’un objet|
|Classe |schéma d’objet|
|Constructeur |méthode pour créer un objet|
|Encapsulation |les objets gèrent leurs données en interne|
|Getters |méthode pour consulter des attributs|
|Méthode |suite d’instruction|
|Objet |entité principale de la POO|
|Programmation orientée objet (paradigme|
|Retours |données renvoyées par une méthode|
|Setters |méthode qui modifie un attribut|
|Types |nature d’une variable|

## Mots clefs
|**Mot-clé**|**Utilisation**|
|-|-|
|class |permet de créer une classe|
|default |modificateur d’accès : accessible par les types similaires|
|new |pour créer un nouvel objet|
|private |modificateur d’accès : seul l’objet a accès aux données|
|protected |modificateur d’accès : default + heritage|
|public |modificateur d’accès : données libres|
|return |permet de retourner une variable|
|this |appel l’objet dans sa propre classe)