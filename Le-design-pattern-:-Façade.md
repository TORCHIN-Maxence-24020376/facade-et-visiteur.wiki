# Introduction au design pattern

La Façade est un design pattern structurel qui fournit une interface simplifiée à un ensemble de classes ou à un sous-système complexe.
L’objectif est de réduire la complexité apparente, d’éviter les dépendances dispersées et de permettre à un client d’utiliser un système via un point d’entrée unique, sans avoir à connaître tous ses composants internes.

La Façade n’ajoute aucune nouvelle logique : elle regroupe simplement les appels vers les modules existants. Elle n’est donc pas un “god object” mais plutôt un orchestrateur léger. Ce pattern permet d’améliorer la lisibilité et de limiter les couplages, tout en conservant la liberté d’évolution du sous-système.

# Principe

La Façade est généralement définie comme une classe qui instancie ou reçoit les composants internes du sous-système puis expose des méthodes simples qui réalisent des actions plus complexes en interne.

# Schémas

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/0d66deb2-510b-451b-a2a6-138be61df6f7" />


