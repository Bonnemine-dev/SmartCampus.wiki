

[[_TOC_]]

---

### Entités 

#### Diagramme Entité Associations 

<img src="../img/diagramme-entites-v2.png" width="700">

- **Batiment** : un bâtiment possède un **nom** (comme par exemple "Bâtiment D") et une **description** donnant plus de détail sur le bâtiments.
- **Salle** : une salle possède un **nom** (comme par exemple "D004"), un **étage** (0,1,2,3), un **numéro** (entre 1 et 7), une **orientation** (Nord, Sud, Est, Ouest), un **nombre de fenêtre**, qui est utilisé pour évaluer la taille d'une pièce (pièce a deux fenêtre < pièce à 4 fenêtre), un **nombre d'ordinateurs**, et le **bâtiment** auquel elle appartient.
- **SA** : un système d'acquisition possède un **numéro**, un **nom** (comme par exemple "SA-001"), un **état** ("en marche", "etteint", "probleme") et une boolean **disponible** qui est a true si il est disponible et false si n'est pas disponible.   
- **Experimentation** : une expérimentation comprend une **salle** et un **SA** mais aussi une **date de demande** qui correspond a la date a laquelle le chargé de mission a demander l'installation de cette expérimentation, une **date d'installation** pouvant ne pas être donnée dans le cas ou l'installation n'a pas encore eu lieu et un **etat** ("a installer","installer","a retirer","retirer").
- **Donnees** : un nuplet de donnees comprend une **experimentaion** avec une **temperature**, une **humidite** et un **taux de carbone** mais aussi une **date** corespondant au jour, a l'heure et a la minute de de cette remontee de donnees.

---

### Routes

<div align="center">
   <img src="../img/diagram_des_routes_iteration2.png" width="700">
</div>

```
Page de connexion

URL : /
Vue : index.html.twig
Contrôleur : ConnexionController
Action : index()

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