
```
page acceuil
URL: /
Vue : acceuil.html.twig
Contrôleur : UtilisateurController
Action : index ()

Page de connexion

URL : /connexion
Vue : index.html.twig
Contrôleur : ConnexionController
Action : connexion()

Accéder à l'espace Chargé de Mission

URL : /charge-de-mission
Redirige vers /charge-de-mission/tableau-bord

Accéder à l'espace Chargé de Mission

URL : /charge-de-mission/tableau-bord
Vue : tableau-de-bord.html.twig
Contrôleur : ChargeMissionController
Action : afficherEspaceChargeMission()

Consulter le plan d'expérimentation

URL : /charge-de-mission/plan-dexperimentation
Vue : plan-experimentation.html.twig
Contrôleur : ChargeMissionController
Action : index()

Afficher la liste des salles ayant une expérimentation

URL : /charge-de-mission/liste-salles
Vue : liste-salles.html.twig
Contrôleur : ChargeMissionController
Action : listerSalles()

Afficher les données d'une salle ayant une expérimentation

URL : /charge-de-mission/liste-salles/detail-salle/{nom-salle}
Vue : detail-salle.html.twig
Contrôleur : SalleController
Action : detailSalle(SAId)

Ajouter une expérimentation

URL : /charge-de-mission/ajouter-experimentation/{nomsalle}
Vue : ajouter-experimentation.html.twig
Contrôleur : ExperimentationController
Action : ajouterExperimentation(SAId)

Supprimer une expérimentation

URL : /charge-de-mission/supprimer-experimentation{nomsalle}
Vue : supprimer-experimentation.html.twig
Contrôleur : ExperimentationController
Action : supprimerExperimentation(SAId)

Regarder la liste des souhaits du chargé de mission

URL : /technicien
Redirige vers /technicien/liste-souhaits

Regarder la liste des souhaits du chargé de mission

URL : /technicien/liste-souhaits
Vue : liste-souhaits.html.twig
Contrôleur : TechnicienController
Action : index()

Gérer les SA

URL : /technicien/gestion-sa
Vue : gestion-sa.html.twig
Contrôleur : TechnicienController
Action : gestionSa()

Ajouter un SA

URL : /technicien/gestion-sa/ajouter-sa
Vue : ajouter-sa.html.twig
Contrôleur : SAController
Action : ajouterSa()
Modifier un SA

URL : /technicien/gestion-sa/modifier-sa/{nomsa}
Vue : modifier-sa.html.twig
Contrôleur : SAController
Action : modifierSa(SAId)

Modifier un SA

URL : /technicien/gestion-sa/retirer-sa/{nomsa}
Vue : retirer-sa.html.twig
Contrôleur : SAController
Action : retirerSa(SAId)

Voir les données d'un SA

URL : /technicien/gestion-sa/detail-sa/{nomsa}
Vue : detail-sa.html.twig
Contrôleur : SAController
Action : detailSa(SAId)
```