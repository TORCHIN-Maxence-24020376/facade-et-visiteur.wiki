# Introduction au design pattern

Le Visiteur est un design pattern qui permet de séparer des opérations/algorithmes d'une structure d'objets sur lesquels ils opèrent.
Elle permet d'ajouter facilement des fonctionnalités, opérations (= nouveau Visiteur) sans toucher aux anciennes et sans modifier la hiérarchie. Cependant, ajouter de nouveaux types engendrera une modification obligatoire de tous les Visiteurs.

Le Visiteur est défini avec une interface qui contiendra une méthode `visit(...)` et ceux pour chaque type concret, c’est-à-dire des interfaces ou classe abstraite ou des types précis comme des additions ou des multiplications, et chaque élément implémente `accept(...)` pour appeler la méthode visit correspondante.

### Exemple de schéma :
> ![Visitor](https://github.com/user-attachments/assets/9bb63592-ddbd-4082-a855-afd29d9f93dd)



## Exemple d'utilisation

