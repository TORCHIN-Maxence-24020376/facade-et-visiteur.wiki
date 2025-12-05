# Pour finir : bien comprendre les 2 Design Patterns
## Comparaison des patrons Façade et Visiteur

| Critère                               | Façade                                                                                     | Visiteur                                                                                                      |
|---------------------------------------|--------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| Famille de Design Pattern             | **Structurel** <br/> *(Manière d'organiser les classes en séparant interface et implémentation)*| **Comportemental** <br/> *(Manière d'organiser les objets en expliquant le fonctionnement des algorithmes impliqués)*                     |
| Idée principale                       | Fournir une **interface simplifiée** vers un sous-système complexe.                       | Séparer les **opérations** de la **structure d’objets** sur laquelle elles s’appliquent.                     |
| Type de problème traité               | Trop de classes / API complexes à manipuler directement.                                   | Beaucoup d’opérations différentes sur une hiérarchie d’objets relativement stable.                           |
| Objectif                              | Réduire la complexité d’utilisation et **masquer les détails internes** du sous-système.  | Faciliter l’ajout de **nouvelles opérations** sans modifier les classes d’éléments.                          |
| Impact sur la structure d’objets      | Ne modifie pas la structure interne, la façade se contente de la **regrouper**.           | Nécessite que chaque élément implémente `accept(Visitor)` et soit connu des visiteurs.                       |
| Ajout d’une nouvelle opération        | Se fait généralement en **modifiant la façade** (ajout d’une méthode) et le sous-système. | Très simple : on **ajoute un nouveau visiteur** qui implémente les méthodes `visit(ElementX)`.               |
| Ajout d’un nouveau type d’élément     | Sans impact direct : la façade peut rester inchangée si l’API externe ne bouge pas.       | Coûteux : il faut **modifier tous les visiteurs** existants pour gérer le nouvel élément.                    |
| Couplage                              | Façade couplée au sous-système, mais le reste du code est **moins couplé** à ce dernier.  | Couplage **fort** entre visiteurs et types d’éléments concrets.                                             |
| Encapsulation                         | Renforce l’encapsulation, le client ne voit plus les détails du sous-système.             | Peut affaiblir l’encapsulation (besoin de getters pour que le visiteur accède aux données internes).         |
| Complexité perçue par le client       | Diminue : le client appelle quelques méthodes simples de la façade.                       | Augmente : nécessite de comprendre `Visitor`, `accept()`, `visit()`, et le mécanisme de double dispatch.     |
| Nombre de classes typique             | 1 classe façade + sous-système existant.                                                   | Interface `Visitor` + plusieurs visiteurs concrets + hiérarchie d’éléments avec `accept()`.                 |
| Quand l’utiliser                      | Quand l’API est trop verbeuse/complexe et qu’il faut une **entrée unique** plus simple.   | Quand la **structure d’objets est stable**, mais que les **opérations changent ou se multiplient** souvent. |
| Exemples typiques                     | API graphique complexe, services externes, modules métier lourds.                         | AST de compilateur, analyse de documents, traitement de scènes graphiques.                                   |
| Risque principal                      | Façade trop “grosse” (God object) si on y met tout et n’importe quoi.                     | Explosion du nombre de méthodes `visit()` et forte maintenance si la hiérarchie évolue souvent.             |


## FAQ : Façade et Visiteur 
### 1. Questions sur la Façade 
❓ **Q1 : "Est-ce que la Façade m'interdit d'accéder aux classes internes ?"**

💡 Réponse :
Non, pas strictement. La Façade est un facilitateur, pas une prison.
Son but est de fournir une interface simplifiée par défaut. Cependant, si un développeur a besoin d'une fonctionnalité très spécifique cachée au fond du système, il peut généralement contourner la façade et instancier les classes internes directement (sauf si on les a volontairement rendues `private` ou `package-protected`).
__________________________________________________________________________________________________________________________________________________________


❓ **Q2 : "En quoi la réduit-elle le couplage ?"**

💡 Réponse :
Sans Façade, le code Client (ex: le Main) est lié à 10 classes différentes (`Moteur`, `Freins`, `Injecteurs`...).
Avec la Façade, le Client n'est lié qu'à une seule classe (la Façade). Si on change le fonctionnement interne du moteur, on modifie uniquement la Façade, et le Client ne voit rien. C'est le principe de l'**encapsulation**.

### 2. Questions sur le Visiteur
❓ **Q1 : "Pourquoi répéter return `visitor.visit(this);` dans chaque classe ? Ne peut-on pas factoriser ça ?"**

💡 Réponse technique :
Non, c'est impossible, et c'est tout le secret du pattern !
Même si le texte du code est identique, le sens du mot-clé `this` change pour le compilateur dans chaque classe.

Dans la classe `Nombre`, `this` est de type `Nombre`. Le compilateur lie donc l'appel à `visitor.visit(Nombre n)`.

Dans la classe `Addition`, `this` est de type `Addition`. Le compilateur lie donc l'appel à `visitor.visit(Addition a)`.

Si on déplaçait ce code dans une classe mère abstraite, `this` serait considéré comme une `Expression` générique, et le compilateur ne saurait pas quelle méthode `visit` spécifique appeler (ou appellerait `visit(Expression e)` si elle existait, ce qui n'est pas ce qu'on veut).
__________________________________________________________________________________________________________________________________________________________
❓**Q2 : "C'est quoi le 'Double Dispatch' ?"**

💡 Réponse : C'est le mécanisme qui permet de trouver la bonne méthode à exécuter en deux étapes (d'où le "Double"). Prenons l'exemple de votre `EvalVisiteur` :

Étape 1 : Le premier saut (`accept`)
Quand on fait `expr.accept(eval)`, Java regarde le type réel de `expr`.
Si c'est une `Addition`, il saute dans la méthode `Addition.accept(Visiteur v)`.

Étape 2 : Le deuxième saut (`visit`)
À l'intérieur de `Addition.accept`, le code fait : `visitor.visit(this)`;.
Ici, this est l'objet `Addition`. Le compilateur sait donc qu'il doit appeler spécifiquement la méthode `visit(Addition a)` de l'`EvalVisiteur`, et non pas `visit(Nombre)` ou `visit(Multiplication)`.