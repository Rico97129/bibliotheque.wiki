# Lister les ouvrages par auteur
## Récit utilisateur
## Conception
### Diagramme de séquence
![ouvragesParAuteurSequence](https://user-images.githubusercontent.com/108510083/220338871-34d223bf-18f0-4d39-8816-b8ad54e21806.png)

Code plantuml du diagramme :
<pre>
@startuml
participant Navigateur
participant Vue

Navigateur -> Controleur: GET ouvragesParAuteur?idAuteur=id
Controleur -> Controleur: id présent et entier ?
Controleur -> Dao: OuvrageDao::getByIdAuteur(id)
Dao -> SGBD: SELECT ...
SGBD --> Dao: lignes ou erreur
Dao --> Controleur: array(Ouvrage)\nstocké dans $ouvrages
Controleur -> Vue: ouvragesV.php

@enduml
</pre>