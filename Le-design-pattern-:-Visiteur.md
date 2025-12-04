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

**Note :** Nous vous conseillons d'avoir une arborescence de ce type-là :

> <img width="297" height="394" alt="image" src="https://github.com/user-attachments/assets/6e51b070-c2fd-4a97-924d-3127730fb45c" />

### Voici les classes implémentant `accept(...)` :
```Java
// Interface Expression.java
public interface Expression
{
    <R> R accept(Visiteur<R> visitor);
}

// Classe Nombre.java
public class Nombre implements Expression
{
    private final double valeur;

    public Nombre(double valeur)
    {
        this.valeur = valeur;
    }

    public double getValeur()
    {
        return valeur;
    }

    @Override
    public <R> R accept(Visiteur<R> visitor)
    {
        return visitor.visit(this);
    }
}

// Classe Addition.java
public class Addition implements Expression
{
    private final Expression gauche;
    private final Expression droite;

    public Addition(Expression gauche, Expression droite)
    {
        this.gauche = gauche;
        this.droite = droite;
    }

    public Expression getGauche()
    {
        return gauche;
    }

    public Expression getDroite()
    {
        return droite;
    }

    @Override
    public <R> R accept(Visiteur<R> visitor)
    {
        return visitor.visit(this);
    }
}

// Classe Multiplication.java
public class Multiplication implements Expression
{
    private final Expression gauche;
    private final Expression droite;

    public Multiplication(Expression gauche, Expression droite)
    {
        this.gauche = gauche;
        this.droite = droite;
    }

    public Expression getGauche()
    {
        return gauche;
    }

    public Expression getDroite()
    {
        return droite;
    }

    @Override
    public <R> R accept(Visiteur<R> visitor)
    {
        return visitor.visit(this);
    }
}
```

### Voici les classes implémentant les méthodes `visit(...)` :
```Java
// Interface Visiteur.java
public interface Visiteur<R>
{
    R visit(Nombre n);
    R visit(Addition a);
    R visit(Multiplication m);
}

// Classe EvalVisiteur.java
public class EvalVisiteur implements Visiteur<Double>
{

    @Override
    public Double visit(Nombre n)
    {
        return n.getValeur();
    }

    @Override
    public Double visit(Addition a)
    {
        Double g = a.getGauche().accept(this);
        Double d = a.getDroite().accept(this);
        return g + d;
    }

    @Override
    public Double visit(Multiplication m)
    {
        Double g = m.getGauche().accept(this);
        Double d = m.getDroite().accept(this);
        return g * d;
    }
}

// Classe PrintVisiteur.java
public class PrintVisiteur implements Visiteur<String>
{
    @Override
    public String visit(Nombre n)
    {
        double v = n.getValeur();
        if (v == (long) v)
        {
            return String.format("%d", (long) v);
        }
        return Double.toString(v);
    }

    @Override
    public String visit(Addition a)
    {
        String g = a.getGauche().accept(this);
        String d = a.getDroite().accept(this);
        return "(" + g + " + " + d + ")";
    }

    @Override
    public String visit(Multiplication m)
    {
        String g = m.getGauche().accept(this);
        String d = m.getDroite().accept(this);
        return "(" + g + " * " + d + ")";
    }
}
```

### Voici la classe d'exécution, Main :
```Java
// Classe Main.java
public class Main
{
    public static void main(String[] args)
    {
        // (1 + 2) * 3
        Expression one = new Nombre(1);
        Expression two = new Nombre(2);
        Expression three = new Nombre(3);

        Expression add = new Addition(one, two);             // (1 + 2)
        Expression expr = new Multiplication(add, three);    // (1 + 2) * 3

        // Evaluation
        EvalVisiteur eval = new EvalVisiteur();
        double result = expr.accept(eval);
        System.out.println("Résultat : " + result);          // resultat = 9.0

        // Impression
        PrintVisiteur printer = new PrintVisiteur();
        String s = expr.accept(printer);
        System.out.println("Chaîne lisible : " + s);         // affiche = ((1 + 2) * 3)
    }
}
```
### Voici le schéma UML correspondant à l'exemple :
> <img width="1658" height="500" alt="image" src="https://github.com/user-attachments/assets/0742b922-5b7f-4c80-9701-f6c09156e5a9" />

# Patron de conception Visiteur – Avantages / Inconvénients

## Avantages

| Avantage                                      | Explication                                                                                                  |
|----------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| Séparation des responsabilités               | Les classes d’éléments gardent leur rôle structurel, la logique métier est déplacée dans les visiteurs.     |
| Ajout simple de nouvelles opérations         | Pour un nouveau traitement (export, calcul, log…), on crée un nouveau Visitor sans modifier les éléments.   |
| Centralisation de la logique métier          | Toute la logique liée à une opération donnée est située dans une seule classe de visiteur.                  |
| Double dispatch                              | Le comportement dépend à la fois du type concret de l’élément et du type de visiteur (`visit(ElementX)`).   |
| Réduction des `if` / `switch` / `instanceof` | Le mécanisme `accept(visitor)` + `visit(X)` remplace les tests de type dispersés dans le code.              |
| Adapté aux structures complexes              | Très utile pour parcourir des arbres (AST, documents, scènes graphiques) avec plusieurs opérations possibles.|

## Inconvénients

| Inconvénient                                 | Explication                                                                                                         |
|----------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| Ajout d’un nouvel élément coûteux            | Ajouter une nouvelle classe d’élément impose de modifier **tous** les visiteurs existants (`visit(NouvelElement)`). |
| Couplage fort visiteur ↔ éléments            | Chaque visiteur connaît tous les types d’éléments concrets, ce qui rigidifie l’architecture.                        |
| Overkill pour les petits projets             | Le nombre d’interfaces/classes (Visitor, `accept`, etc.) ajoute de la complexité inutile sur de petits projets.     |
| Encapsulation parfois affaiblie              | Le visiteur a souvent besoin d’accéder aux détails internes, obligeant à exposer des getters supplémentaires.       |
| Mauvais si la hiérarchie évolue souvent      | Si l’on modifie fréquemment les types d’éléments, la maintenance de tous les visiteurs devient lourde.              |
| Code verbeux / beaucoup de boilerplate       | Multiplication des méthodes `visit(X)` même quand elles sont presque vides ou très similaires.                      |