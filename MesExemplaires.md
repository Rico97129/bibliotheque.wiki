# Lister les exemplaires d'un ouvrage
## Récit utilisateur
En tant que visiteur
Je peux lister les exemplaires d'un ouvrage<br/>
Pour voir s'il est disponible et où.<br/>

### Critères d'acceptation
L'adresse de la page contient le id de l'ouvrage
1.  Chaque exemplaire affiche le nom de la bibliothèque
1.  Si l'exemplaire est disponible, c'est indiqué
1.  Sinon, la date de retour est indiquée
1.  La liste est triée par ordre alphabétique d## es noms de bibliothèques



## Conception
### Diagramme de séquence
![exemplairesSequence](https://user-images.githubusercontent.com/50031163/220888817-5c4446a0-572d-42cd-a154-99aa2f9fa0db.png)

<pre>@startuml
participant Navigateur
participant Vue

Navigateur -> Controleur: GET exemplaires?idOuvrage=id
Controleur -> Controleur: id présent et entier ?
Controleur -> Dao: ExemplaireDao::getByIdOuvrage(id)
Dao -> SGBD: SELECT ...
SGBD --> Dao: lignes ou erreur
Dao --> Controleur: array(Exemplaire)\nstocké dans $exemplaires
Controleur -> Vue: exemplairesV.php

@enduml
</pre>

## étape se réalisation
1. id d'ouvrage en dure sur le controller
1. le controller met l'id en dure $idOuvrage et $idEmrunt puis afficher la vue
1. faire appelle la couche dao pour recupere les exemplaire
1. le controller recupere le id


# Cas de test

1. la liste d'ouvrage avec 2 ouvrages differents
1. pour un ouvrage il faut avoir un exemplaire emprunter et un non emprunter avec les bibliotheques differentes

