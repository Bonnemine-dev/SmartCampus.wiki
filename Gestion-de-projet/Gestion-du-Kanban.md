> Cette page définit les règles à respecter pour la gestion du Kanban. 📋 <br>
> Lien vers le KanBan du GitLab (Issues Board) [ici](https://forge.iut-larochelle.fr/2023-2024-but-info2-a-sae34/l2/l22/sae3-l22/-/boards)

<div align="center">
    <img src="https://upload.wikimedia.org/wikipedia/commons/b/b4/Abstract_Kanban_Board.svg" width="500">
</div>

---

## Le Kanban 📋

[[_TOC_]]

---

### Colonnes principales 

1. **STUDYING (ÉTUDE)** :
   - Cette colonne est destinée aux éléments qui nécessitent une analyse approfondie avant d'être planifiés ou attribués à un membre de l'équipe.
   - Les éléments dans cette colonne sont généralement des idées, des problèmes ou des tâches qui doivent être étudiés en détail pour comprendre leur portée et leurs exigences.

2. **TO DO (À FAIRE)** :
   - Les éléments dans cette colonne sont prêts à être exécutés, mais ils n'ont pas encore été assignés à un membre de l'équipe.
   - C'est la prochaine étape pour les tâches ou les problèmes qui ont été étudiés et sont prêts à être planifiés.

3. **DOING (EN COURS)** :
   - Les éléments dans cette colonne sont en cours d'exécution par les membres de l'équipe.
   - Cela indique que les ressources sont actuellement allouées à ces tâches et qu'elles sont en train d'être traitées.

4. **DONE (TERMINÉ)** :
   - Les éléments qui ont été terminés avec succès et qui ont satisfait aux critères de finition (Definition of Done - DoD) se trouvent dans cette colonne.
   - Cela signifie que la tâche a été développée, testée, revue et est prête à être livrée ou déployée.

5. **CHECK (VÉRIFICATION)** :
   - Les éléments dans cette colonne sont en attente de vérification finale avant d'être déplacés dans la colonne "DONE".
   - Cela peut inclure des étapes de vérification de la qualité, de revue de code ou de tests finaux.

6. **RELEASE (LIVRAISON)** :
   - Cette colonne est destinée aux éléments prêts à être déployés ou livrés aux utilisateurs finaux.
   - Les éléments qui atteignent cette colonne ont été approuvés, testés et sont prêts à être mis en production.

---

### Definition of Readey (DoR)

1. **Description de la Tâche** :
   - La tâche est décrite en détail, y compris l'objectif, les exigences et le contexte.

2. **Critères d'Acceptation** :
   - Les critères d'acceptation sont définis pour évaluer si la tâche est terminée avec succès.

3. **Assignation de la Tâche** :
   - La tâche est attribuée à un membre de l'équipe responsable de son exécution.

4. **Échéance** :
   - Une date limite claire est définie pour la réalisation de la tâche.

5. **Branches Git Créées** :
   - Une branche Git distincte est créée pour cette tâche, suivant la convention de nommage appropriée.

6. **Liens Git et Problèmes Associés** :
   - Les liens vers les branches Git et les problèmes associés sont fournis sur la carte de la tâche.

7. **Priorité** :
   - La priorité de la tâche est définie (par exemple, à l'aide d'une étiquette couleur).

8. **Ressources Disponibles** :
   - Toutes les ressources nécessaires (logiciels, matériel, accès, etc.) sont mises à disposition de l'exécutant.

9. **Dépendances et Obstacles** :
   - Les dépendances avec d'autres tâches ou obstacles potentiels sont identifiés et traités.

10. **Scénario de démonstration** :
   - Un scénario de démonstration pour les critères d'acceptation, aidant ainsi à comprendre comment la tâche sera évaluée.

---

### Definition of Done (DoD)  

1. **Code Écrit et Testé** :
   - Le code source associé à la tâche est écrit, propre et fonctionnel.
   - Des tests unitaires et/ou d'intégration sont inclus et réussissent.

2. **Revues de Code Effectuées** :
   - Une revue de code a été effectuée par un pair de l'équipe et les commentaires ont été pris en compte.

3. **Critères d'Acceptation Remplis** :
   - Tous les critères d'acceptation définis lors de la phase de définition du prêt sont satisfaits.

4. **Documentation Mise à Jour** :
   - Toute documentation pertinente, telle que la documentation du code source ou les commentaires, est mise à jour pour refléter les changements apportés.

5. **Branches Git Fusionnées** :
   - Les branches Git sont fusionnées avec succès dans la branche de dev.

6. **Revérification des Bugs** :
   - Les bugs liés à la tâche ont été revérifiés et ne se reproduisent plus.

7. **Approbation du PO** :
   - Le PO a approuvé le travail réalisé et les critères de finition sont validés.

---

### Exemple

[Lien miro vers l'exemple](https://miro.com/app/board/uXjVNehg738=/?moveToWidget=3458764569272833570&cot=14)