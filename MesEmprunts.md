# Lister mes emprunts
## Récit utilisateur
En tant qu'abonné<br/>
Je peux gérer mes emprunts<br/>
Pour savoir où j'en suis, et prolonger mes emprunts sans me déplacer.

### Critères d'acceptation
1. Je dois être connecté (en tant qu'abonné)
1. Chaque ligne affiche le titre de l'ouvrage, le prénom/nom de l'auteur, le nom de la bibliothèque d'emprunt, et la date de retour prévue
1. Si je n'ai pas prolongé 2 fois ou plus un ouvrage, sa ligne affiche un bouton "Prolonger"
1. Un clic sur "Prolonger" me demande confirmation
1. Si je confirme, la date de retour est décalée du délai de prêt

## Conception
### Diagramme de séquence


![mesEmpruntsSequence](https://user-images.githubusercontent.com/65162040/220353735-b4412446-b5a1-4a97-8e99-1ec8a4dace39.png)

<pre>
@startuml
participant Navigateur
participant Vue

Navigateur -> Controleur: GET /mesEmprunts
Controleur -> Controleur: trouver le user en session
Controleur -> Controleur: user est null ?
Controleur -> Dao: EmpruntDao\n.getByIdAbonne(user.getId())
Dao -> SGBD: SELECT ...
SGBD --> Dao: lignes ou erreur
Dao --> Controleur: array de lignes $emprunts\nou exception
Controleur -> Controleur: exception ?
Controleur -> Vue: mesEmpruntsV.php
Vue --> Navigateur: tableau html\ndes emprunts
@enduml
</pre>

## Etapes de réalisation
1. Le contrôleur met en dur $idUser et $emprunts, et la vue les affiche correctement
1. La dao fournit la liste
1. Le contrôleur récupère le idUser de la session Web.
1. Traiter l'affichage ou non du bouton prolonger
1. Traiter les exceptions sql
