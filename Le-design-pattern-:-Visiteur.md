# Introduction au design pattern

Le Visiteur est un design pattern qui permet de séparer des opérations/algorithmes d'une structure d'objets sur lesquels ils opèrent.
Elle permet d'ajouter facilement des fonctionnalités, opérations (= nouveau Visiteur) sans toucher aux anciennes et sans modifier la hiérarchie. Cependant, ajouter de nouveaux types engendrera une modification obligatoire de tous les Visiteurs.

Le Visiteur est défini avec une interface qui contiendra une méthode `visit(...)` et ceux pour chaque type concret, c’est-à-dire des interfaces ou classe abstraite ou des types précis comme des additions ou des multiplications. Chaque élément implémente `accept(...)` pour appeler la méthode visit correspondante.

### Exemple de schéma :
> ![Visitor](https://github.com/user-attachments/assets/9bb63592-ddbd-4082-a855-afd29d9f93dd)

## Exemple d'utilisation
Pour illustrer tout ça, nous allons vous faire part d'un exemple codé entièrement en Java et non en pseudo code.

Pour notre exemple, nous allons donc partir sur une implémentation typique d'une hiérarchie d'objets qui représentera des expressions mathématiques comme des additions ou encore des multiplications. Nous utiliserons par la suite le Visiteur pour définir deux traitements différents, ces deux traitements seront pour cet exemple :
* Un visiteur qui évalue l’expression ;
* Un visiteur qui génère une chaîne lisible ;

**Note :** Chaque classe Java ci-dessous se trouve dans un `.java`. Nous vous conseillons également d'avoir une arborescence de ce type-là :

> <img width="297" height="394" alt="image" src="https://github.com/user-attachments/assets/6e51b070-c2fd-4a97-924d-3127730fb45c" />


```Java



```


# Avantages et inconvénients de son utilisation
| Avantages | Inconvenients 
| - | - |
| - | - |
| - | - |