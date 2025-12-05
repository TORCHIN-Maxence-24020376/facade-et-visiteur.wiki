# Introduction au design pattern

La Façade est un design pattern structurel qui fournit une interface simplifiée à un ensemble de classes ou à un sous-système complexe.
L’objectif est de réduire la complexité apparente, d’éviter les dépendances dispersées et de permettre à un client d’utiliser un système via un point d’entrée unique, sans avoir à connaître tous ses composants internes.

La Façade n’ajoute aucune nouvelle logique : elle regroupe simplement les appels vers les modules existants. Elle n’est donc pas un [god object](https://en.wikipedia.org/wiki/God_object) mais plutôt un orchestrateur léger. Ce pattern permet d’améliorer la lisibilité et de limiter les couplages, tout en conservant la liberté d’évolution du sous-système.

# Principe

La Façade est généralement définie comme une classe qui instancie ou reçoit les composants internes du sous-système puis expose des méthodes simples qui réalisent des actions plus complexes en interne.

### Schéma :
<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/0d66deb2-510b-451b-a2a6-138be61df6f7" />

## Exemple d'utilisation 

Les classes Moteur, Transmission, Freins constituent un sous-système chacune a ses propres méthodes, et pour démarrer ou arrêter la voiture, le client devrait appeler plusieurs méthodes dans le bon ordre.
La classe VoitureFacade offre une interface simple: demarrerVoiture() et arreterVoiture()
Le client n'a pas besoin de connaître la structure interne du sous-système: il utilise simplement la façade.

```Java

class Moteur {
    public void demarrer() { System.out.println("Moteur démarré"); }
    public void arreter()  { System.out.println("Moteur arrêté"); }
}

class Transmission {
    public void engager()   { System.out.println("Transmission engagée"); }
    public void desengager(){ System.out.println("Transmission désengagée"); }
}

class Freins {
    public void activer()   { System.out.println("Freins activés"); }
    public void relacher()  { System.out.println("Freins relâchés"); }
}


class VoitureFacade {
    private Moteur moteur     = new Moteur();
    private Transmission trans = new Transmission();
    private Freins freins     = new Freins();

    public void demarrerVoiture() {
        moteur.demarrer();
        trans.engager();
        freins.relacher();
        System.out.println("Voiture démarrée — prêt à rouler.");
    }

    public void arreterVoiture() {
        freins.activer();
        trans.desengager();
        moteur.arreter();
        System.out.println("Voiture arrêtée.");
    }
}
```


# Avantages et inconvénients de son utilisation
| Avantages | Inconvénients |
| - | - | 
| - Simplifie l'utilisation du système (interface claire et compacte) | - Peut devenir une classe « dieu » de l’application si elle a trop de responsabilités| 
| - Réduit le couplage entre client et sous-systèmes | - Inciter à masquer trop de logique, donc débogage difficile car on ne sait pas d’où vient le problème exactement| 
| - Réduit le couplage entre client et sous-systèmes| - Ne règle pas les problèmes du sous-système|
| - Cloisonne la complexité interne | - Peut être un point central de dépendance s’il est mal conçu|
| - Facilite la maintenance (les changements internes n’impactent pas le client)|  |
| -  Améliore la lisibilité du code|  |
| - Favorise une architecture en couches (pattern architectural) |  | 