# Introduction
## Contexte
Pour ce travail d'APP, nous avons dû travailler sur 2 design patterns, les Façades et les Visiteurs. Il a été fait en groupe de 6 composé de : 
* MEJEAN Oriane
* MEKIDICHE Idris
* RATIA Karmen
* RIBBE Jules
* TORCHIN Maxence

## Comparaison des patrons Façade et Visiteur

| Critère                               | Façade                                                                                     | Visiteur                                                                                                      |
|---------------------------------------|--------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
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