[Traduction du readme original](https://github.com/mikefultonbluemix/zbrew)

# zbrew
_zbrew_ est une expérience, inspirée de la technologie d'installation Mac **brew**. 

_zbrew_ vous permet de rechercher, sécuriser, installer et configurer des logiciels sur z/OS en utilisant une approche normative, en particulier en ce qui concerne les conventions de dénomination pour les logiciels.

***Philosophie de développement zbrew***

1. L'automatisation est primordiale. La seule façon de réduire considérablement le temps est l'automatisation.
2. Étant donné que notre philosophie est de travailler avec une approche normative automatisée, _zbrew_ doit définir son propre ensemble de _Best Practices_ pour l'installation et la configuration automatisées des logiciels z/OS afin d'atteindre la première place. 
3. _zbrew_ ne sera pas utile avec une approche tout ou rien. _zbrew_ doit interagir avec l'installation et la configuration de logiciel traditionnelles. 
4. _zbrew_ a besoin de feedback pour s'assurer que ces _Best Practices_ peuvent être appliquées sur les sites du monde réel.

***Modèle Diviser pour mieux Régner***

z/OS est un système d'exploitation complexe, multi-tenant et multi-applicatif responsable de la gestion des plus grandes entreprises du monde. 
En tant que tel, l'installation et la configuration d'un logiciel peuvent nécessiter la participation de plusieurs personnes au processus, ainsi que les exigences d'installation spécifiques au produit. De plus, il est essentiel que l'installation et la configuration du logiciel z/OS soient automatisées afin que les compétences spécialisées des programmeurs de systèmes puissent être utilisées pour des tâches de plus haut niveau plutôt que celles plus banales 
de l'installation et la configuration manuelles sujettes aux erreurs. Enfin, avec l'émergence d'environnements de développement et de test autonomes pour une utilisation individuelle ou en petites équipes, la nécessité d'une installation simple et automatisée des logiciels z/OS sur ces systèmes sans avoir besoin de programmeurs de systèmes devient plus critique. 

_zbrew_ s'attaque à ces problèmes en fournissant des services pour les fonctions communes (comme la réception et l'application de logiciels de ShopZ) et en déléguant des fonctions spécifiques aux produits en question. _zbrew_ délègue trois fonctions au produit sous-jacent :

- **Contrôle des conditions préalables** : les produits nécessitent d'autres logiciels pour fonctionner correctement. Avant d'installer le logiciel, il convient de vérifier que les produits sont disponibles, configurés correctement et qu'ils disposent du niveau de maintenance adéquat.
- **Sécurité** : les produits nécessitent des modifications de sécurité pour fonctionner correctement. Les mises à jour de sécurité sont généralement effectuées par une personne différente sur un système de production (à déterminer... pas encore dans la base de code)
- **Installation** : les produits nécessitent l'allocation de fichiers et la création de répertoires zFS avant de pouvoir effectuer une application SMP/E.
- **Configuration** : les produits doivent être configurés après l'installation du logiciel. Cette étape de configuration peut être aussi simple que l'exécution d'un programme de vérification de l'installation (IVP), mais en général, il y a plusieurs choses nécessaires pour configurer le logiciel.

