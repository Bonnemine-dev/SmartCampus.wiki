> Cette page permet de définir les règles à respecter pour la gestion du GitLab. 🦊

<div align="center">
    <img src="https://fr.wizcase.com/wp-content/uploads/2022/03/GiTlab-lOGO.png" width="250">
</div>

---

## Le GitLab 🦊

[[_TOC_]]

---

### [1] - Architecture des branches du projet 

<img src="../img/git-branches.png" width="800">

---

- `main` ne contient que les release des version complètes et terminées correspondant aux différentes itération (1, 2 et 3). Seul le maintainer à l'autorisation de `push` dans cette branche, et la version doit être vérifiée par toute l'équipe avant d'être released.

- `dev` contient les version terminées et vérifiées des différentes user stories (US).

- `usvX-nom_us` est une branche correspondant à une User Storiy précise pour une version précise (exemple : `usv1-acces_espace_tech`.
    - Essayez de réduire au maximum le nom de l'US tout en faisant en sorte qu'elle reste identifiable facilement.

- `feat-nom_feature` : ces branches ne sont pas obligatoire et seront utilisées uniquement pour les US conséquentes qui nécéssite un redécoupage.

---

### [2] - Règles de commit

Comme expliqué ci-dessus, les commit/push sur les branches `dev` et `main` doivent obligatoirement être des US ou version totalement terminées et vérifiées par toute l'équipe de développement.

Il est primordial de respecter le format défini ci-dessous pour le message lié au commit (`git commit -m "MESSAGE") :

```bash
git commit -m "<TYPE> (<PORTÉE>) : <SUJET>"
```

On a donc :
```html
<TYPE> : Le type de modification apportée (voir [3])
<PORTÉE> : La fonctionnalité concernée (le nom de l'US) *peut être facultatif car la branche dans laquelle on push correspond déjà à l'US concernée.
<SUJET> : Une courte description de ~100 caractères max. 
```

Si on suit cette règle de nommage, on aura donc par exemple :
```bash
git commit -m "FIX (USv1 Accès espace technicien) : Fix du problème de route pour la page d'accueil"
```

---

### [3] - Catégorisation des commit

Ci-dessous un tableau pour trouver plus facilement le type de modification (<TYPE>) à mettre dans votre message de commit.

| CATEGORIES | DESCRIPTION |
|------------|-------------|
| FIX | Correction d’un bug |
| TEST | Ajout ou modification de tests |
| FEAT | Ajout d’une nouvelle fonctionnalité |
| DOCS | Rédaction ou mise à jour de documentation |
| PERF | Amélioration des performances |
| QUAL | Modification qui n’apporte ni nouvelle fonctionnalité ni d’amélioration de performances |
| CONF | Changements concernant les fichiers de configuration |
| OTHER | Tout autre changements/modifications/ajout qui ne rentre pas dans les catégories précédentes |
| STYLE | Changement ou ajout liée au style de la page |

