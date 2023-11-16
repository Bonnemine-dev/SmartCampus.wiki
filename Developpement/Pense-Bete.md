> Ici, vous trouverez un pense-bête  pour certaines commandes et autres de l'app Symfony :pencil2:

## Pense Bête :computer:

### Packages installés

```bash
composer require symfony/maker-bundle --dev
composer require symfony/twig-bundle
composer require symfony/asset
composer require --dev orm-fixtures
composer require --dev doctrine/doctrine-fixtures-bundle
composer require fakerphp/faker
composer require form validator
```

Pour installer tout les packages d'un coup en arrivant sur le projet (si nécéssaires) :
```bash
docker exec -it but-info2-a-sae3-sfapp bash
cd sfapp
composer install
```

---

### Vider le cache

Si le fichier de style ne se met pas à jour, il faut vider le cache de l'application Symfony :
```bash
bin/console cache:clear
```

Une autre solution plus simple consiste à simplement désactiver le cache dans l'inspecteur de Chrome dans l'onglet Réseau/Network > Désactiver le cache/Disable cache

---

### Bug du .env

Si vous avez un problème avec le fichier `.env`, c'est surement que vous devez le créer. Pour cela, créer le fichier `.env` dans le dossier `sae-l22/sfapp` puis modifier le comme ci-dessou en fonction de votre OS :

**Linux**
```bash
USER_NAME=jmalki01
USER_ID=58708
GROUP_NAME=jmalki01
GROUP_ID=2001

# En Remplacant par les bonnes valeurs
```

**MacOS**
```bash
###> symfony/framework-bundle ###
APP_ENV=dev
APP_SECRET=ef818af371b22322ebfcd9cacb81bcf8
###< symfony/framework-bundle ###
```

Enfin, si le problème persiste, vérifier que vous avez également le lien vers la base de données dans ce même fichier `.env` :
```bash
DATABASE_URL="mysql://udbsfapp:pdbsfapp@database:3306/dbsfapp?serverVersion=mariadb-10.2.12&charset=utf8"
```

---

### Utiliser les fixtures

Pour utiliser les fixtures (c'est-à-dire insérer un jeu de données aléatoire dans la base), il faut éxécuter les commandes suivantes
En étant dans le répertoire sfapp du container docker : `exec -it but-info2-a-sae3-sfapp bash -c "cd /app/sfapp && exec bash"`

```bash
php bin/console doctrine:fixtures:load
```
*Si votre jeu de donnée ne vous plait pas vous pouvez toujours relancer la commande et générer un nouveau jeu de données.*
- Un `composer install` peut parfois être nécéssaire si vous n'avez pas les bons packages d'installés.

Aussi, il faut que vous ayez fait les migrations au préalable :
```bash
php bin/console doctrine:migrations:migrate
# OU
php bin/console d:m:m
```
