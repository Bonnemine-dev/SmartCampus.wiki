

[[_TOC_]]

---

### Entités 

#### Diagramme Entité Associations 

<img src="../img/diagramme-entites-v3.png" width="700">
    
- **Bâtiment** : Un bâtiment possède un **nom** (comme par exemple "Bâtiment D") et une **description** donnant plus de détails sur le bâtiment.

- **Salle** : Une salle possède un **nom** (comme par exemple "D004"), un **étage** (0, 1, 2, 3), un **numéro** (entre 1 et 7), une **orientation** (Nord, Sud, Est, Ouest), un **nombre de fenêtres**, qui est utilisé pour évaluer la taille d'une pièce (pièce à deux fenêtres < pièce à quatre fenêtres), un **nombre d'ordinateurs**, et le **bâtiment** auquel elle appartient.

- **SA** : Un système d'acquisition possède un **nom** (comme par exemple "SA-001"), un **état** ("en marche", "éteint", "problème") et une valeur booléenne **disponible** qui est à true s'il est disponible et false s'il n'est pas disponible.

- **Expérimentation** : Une expérimentation comprend une **salle** et un **SA**, mais aussi une **date de demande** qui correspond à la date à laquelle le chargé de mission a demandé l'installation de cette expérimentation, une **date d'installation** pouvant ne pas être donnée dans le cas où l'installation n'a pas encore eu lieu, une **date de désinstallation** pouvant ne pas être donnée aussi, et un **état** ("à installer", "installé", "à retirer", "retiré").

- **user** : Cette table correspond au compte utilisateur du technicien et du chargé de mission. On y retrouve donc un **username**, plus souvent dit identifiant dans le langage courant. Nous avons aussi un **rôle** qui définit à quelle page il aura accès. Il possède un **password** ainsi qu'un **plainpassword**. Cela correspond au mot de passe. L'attribut "password" correspond au message haché, et "plainpassword" au mot de passe non haché.
---

### Routes

<div align="center">
   <img src="../img/diagram_des_routes_iteration3.png" width="700">
</div>

```
page acceuil :

URL: /
Vue : utilisateur/index.html.twig
Contrôleur : UtilisateurController
Action : index ()


page details salle utilisateur :

URL : /utilisateur/{nomsalle}
Vue : utilisateur/utilisateur-donnees.html.twig
Contrôleur : UtilisateurController
Action : utilisateur_donnees(nomsalle)


Page de connexion :

URL : /connexion
Vue : connexion/index.html.twig
Contrôleur : ConnexionController
Action : connexion()


route de deconnexion :

URL : /logout
Vue : aucune
Contrôleur : ConnexionController
Action : logout()


page plan d'experimentation chargé de mission :

URL : /charge-de-mission/plan-experimentation
Vue : chargemission/plan-experimentation.html.twig
Contrôleur : ChargeMissionController
Action : index()


page liste des salles :

URL : /charge-de-mission/liste-salles
Vue : chargemission/liste-salles.html.twig
Contrôleur : ChargeMissionController
Action : index()


page tableau de bord :

URL : /charge-de-mission/tableau-de-bord
Vue : chargemission/tableau-de-bord.html.twig
Contrôleur : ChargeMissionController
Action : cm_tableau_de_bord()


page modifier mdp charge de mission : 

URL : /charge-de-mission/modifier
Vue : chargemission/modifier.html.twig
Contrôleur : ChargeMissionController
Action : modifier()


page plan d'expérimentation technicien : 

URL : /technicien/liste-souhaits
Vue : technicien/liste-souhaits.html.twig
Contrôleur : TechnicienController
Action : index()



page gestion des sa : 

URL : /technicien/gestion-sa
Vue : technicien/gestion-sa.html.twig
Contrôleur : TechnicienController
Action : gestion_sa()



page modifier mdp technicien : 

URL : /technicien/modifier
Vue : technicien/modifier.html.twig
Contrôleur : TechnicienController
Action : modifier()


page ajout d'une salle au plan d'exp : 

URL : /charge-de-mission/plan-experimentation/ajouter-salle/{nomsalle}
Vue : chargemission/ajouter-salle.html.twig
Contrôleur : SalleController
Action : ajout_salle(nomsalle)


page  suppression d'une salle au plan d'exp :

URL : /charge-de-mission/plan-experimentation/supprimer-salle/{nomsalle}
Vue : chargemission/supprimer-salle.html.twig
Contrôleur : SalleController
Action : supprimer_salle(nomsalle)


page details salle :

URL : /charge-de-mission/liste-salles/details-salle/{nomsalle}
Vue : salle/details-salle.html.twig
Contrôleur : SalleController
Action : details_salle(nomsalle)


page historique :

URL : /charge-de-mission/liste-salles/historique/{nomsalle}
Vue : salle/historique-salle.html.twig
Contrôleur : SalleController
Action : historique_salle(nomsalle)


page archives :

URL : /charge-de-mission/liste-salles/archives/{nomsalle}
Vue : salle/archives-salle.html.twig
Contrôleur : SalleController
Action : archives_salle(nomsalle)


page diagnostic :

URL : /charge-de-mission/liste-salles/diagnostic/{nomsalle?}
Vue : salle/diagnostic-salle.html.twig
Contrôleur : SalleController
Action : diagnostic_salle(nomsalle)


route ajout experimentation : 

URL : /charge-de-mission/plan-experimentation/ajout-experimentation/{nomsalle}
Vue : aucune
Contrôleur : ExperimentationController
Action : ajouterExperimentation(nomsalle)


route suppression experimentation : 

URL : /charge-de-mission/plan-experimentation/supprimer-experimentation/{nomsalle}
Vue : aucune
Contrôleur : ExperimentationController
Action : supprimerExperimentation(nomsalle)


route modification etat exp : 

URL : /technicien/modifier-etat-experimentation/{etat}/{nomsalle}
Vue : aucune
Contrôleur : ExperimentationController
Action : modifierEtatExperimentation(nomsalle,etat)


page ajout d'un sa : 

URL : /technicien/gestion-sa/ajouter-sa
Vue : sa/ajouter-sa.html.twig
Contrôleur : SAController
Action : index()


page suppression d'un sa : 

URL : /technicien/gestion-sa/supprimer-sa/{nomsa}
Vue : sa/supprimer-sa.html.twig
Contrôleur : SAController
Action : supprimer_sa(nomsa)


route suppression d'un sa : 

URL : /technicien/gestion-sa/suppression-sa/{nomsa}
Vue : aucune
Contrôleur : SAController
Action : valid_supprimer_sa(nomsa)


page details sa : 

URL : /technicien/gestion-sa/details-sa/{nomsa}
Vue : sa/details-sa.html.twig
Contrôleur : SAController
Action : details_sa(nomsa)


route recupération de données : 

URL : /api/captures/{nomsalle?}/{type?}
Vue : aucune
Contrôleur : APIController
Action : index(nomsa=null,type=null)


route recupération de données : 

URL : /api/captures/{nomsalle?}/{type?}/{count?}
Vue : aucune
Contrôleur : APIController
Action : index(nomsa=null,type=null,count=null)


route recupération de données : 

URL : /api/captures/interval/{nomsalle?}/{type}/{date1}/{date2}
Vue : aucune
Contrôleur : APIController
Action : index(nomsa=null,type,date1,date2)
```