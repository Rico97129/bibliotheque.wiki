# Ajouter un ouvrage
## Spécification
### Récit utilisateur
En tant que bibliothecaire <br/>
Je peux gérer mes ouvrages <br/>
Pour en ajouter un.

### Critères d'acceptation
1. Je dois être connecté (en tant que bibliothecaire)
1. Je dois pouvoir taper le titre et avoir une liste deroulante des auteurs dans laquelle choisir
1. Si le titre et l'auteur n'existe pas dans la base de données, je suis redirigié vers la page des ouvrages
1. Si l'ouvrage existe deja, j'en suis averti

## Diagramme de séquence (conception)
![newOuvrageSequence](https://user-images.githubusercontent.com/108510083/221869592-b3293185-6187-4457-9fe6-97c1863b36c9.png)

<pre>
@startuml
participant Navigateur
participant Vue

== formulaire ==
Navigateur -> Controleur: GET /ouvrage/new
Controleur -> Controleur: trouver le user en session
Controleur -> Controleur: user est null ?
Controleur -> Dao: OuvrageRepository injecté en $or\n$auteurs = $or->findAll()
Dao --> Controleur: array de Auteur $auteurs
Controleur -> Controleur: exception ?
Controleur -> Vue: ouvrage/new.html.twig\navec $auteurs
Vue --> Navigateur: formulaire

== ajout ==
Navigateur -> Controleur: POST /ouvrage/new\navec titre, idAuteur
Controleur -> Controleur: titre renseigné ? idAuteur entier ?
Controleur -> Controleur: trouver le user en session
Controleur -> Controleur: user est null ?
Controleur -> Dao: OuvrageRepository injecté en $or\n$or.save($ouvrage)
Controleur -> Controleur: exception (doublon) ?
== si ok ==
Controleur -> Navigateur: redirect("/ouvrage")
Navigateur -> Controleur: GET /ouvrage
== si pas ok ==
Controleur -> Vue: ouvrage/new.html.twig\navec message erreur $message
Vue --> Navigateur: formulaire\navec valeurs et message d'erreur

@enduml</pre>