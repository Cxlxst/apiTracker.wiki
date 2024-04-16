## API tracker de statistiques ingame


### Consigne
Réaliser un projet et mettre en place un appel à API Plateform à l’aide des connaissances acquises durant le premier semestre de l’année. Le sujet est libre mais il est obligatoire d’utiliser certaines ressources (PHP, Symfony et API plateform).

### Installation du projet
1. Cloner le repository
2. Se placer sur la branch preprod `git checkout preprod`
3. Installer la BDD (.sql) sur PhpMyAdmin, la table est nommée "tilt"

## Fonctionnement
_Prenez en compte votre port_
1. Lancer le projet via `php -S 127.0.0.1:8080 -t public`
2. Se rendre sur l'URL http://127.0.0.1:8080/recherche

### Notes
Si une modification ne marche pas, vérifier dans le /api comment est nommé la variable, "users" ou "userss" et modifier en fonction le appelApi.js

Pour les utilisateurs **mac** il faut effectuer une modification dans le .env en ajoutant le mot de passe **`root`** et adapter le port SQL.
`DATABASE_URL="mysql://root:root@127.0.0.1:8889/tilt"`