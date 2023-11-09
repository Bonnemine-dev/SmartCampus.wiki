

[[_TOC_]]

---

### Entités 

#### Diagramme Entité Associations 

<img src="../img/diagramme-entites-v1.png" width="700">

- **Batiment** : un bâtiment possède un **nom** (comme par exemple "Bâtiment D") et une **description** donnant plus de détail sur le bâtiments.
- **Salle** : une salle possède un **nom** (comme par exemple "D004"), un **étage** (0,1,2,3), un **numéro** (entre 1 et 7), une **orientation** (Nord, Sud, Est, Ouest), un **nombre de fenêtre**, qui est utilisé pour évaluer la taille d'une pièce (pièce a deux fenêtre < pièce à 4 fenêtre), un **nombre d'ordinateurs**, et le **bâtiment** auquel elle appartient.
- **SA** : un système d'acquisition possède un **numéro**, un **nom** (comme par exemple "SA-001") et un **état** ("fonctionnel", "non installé", "anormal", "en panne").   
- **Experimentation** : une expérimentation comprend une salle et un SA mais aussi une date de demande qui correspond a la date a laquelle le chargé de mission a demander l'installation de cette expérimentation et une date d'installation pouvant ne pas être donnée dans le cas ou l'installation n'a pas encore eu lieu.

---

### Routes

@startuml

(First usecase)
(Another usecase) as (UC2)
usecase UC3
usecase (Last\nusecase) as UC4

@enduml