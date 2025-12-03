# Prérequis
- Docker (Linux) ou Docker Desktop (Windows)
- Git

# Installation

## Cloner le dépôt de dev

Via http:
```bash
git clone https://github.com/DamienLubet/conduite-projet-dev.git
```

Via ssh:
```bash
git clone git@github.com:DamienLubet/conduite-projet-dev.git
```

## Variables d'environnement

L'application utilise Docker Compose et nécessite un fichier .env pour fonctionner. Vous devez créer un fichier d'environnement à l'emplacement suivant avec un exemple de variables:

### À la racine du projet (`./.env`)

```bash
VITE_API_URL=http://backend:80
MONGO_URI=mongodb://mongo:27017
DB_NAME=M2CP
PORT=8080
JWT_SECRET=secret
JWT_EXPIRES_IN=1d
```

* VITE_API_URL: indique au Frontend l'adresse à utiliser pour se connecter au backend. NE PAS TOUCHER
* MONGO_URI: adresse de la base de données MongoDB. peut être modifié pour utiliser un [Atlas MongoDB](https://www.mongodb.com/products/platform/atlas-database) (il faudra aussi modifier `config/db.js` dans le backend pour pouvoir fonctionner avec un ATLAS
* DB_NAME: Nom de la base de donnée à utiliser)
* PORT: port utilisé pour l'application, doit être un port non utilisé.
* JWT_SECRET: clé secrète utilisée pour signer et vérifier les tokens JWT (authentification).
              Elle doit être longue, complexe, et **gardée secrète**. Ne jamais mettre une valeur faible 
              comme "secret" en production.
* JWT_EXPIRES_IN : temps d’expiration du token JWT pour l’authentification.
                    Format : valeur suivie d’une unité de temps, par exemple :
                    - "1h"  → 1 heure
                    - "30m" → 30 minutes
                    - "7d"  → 7 jours
                    - "10s" → 10 secondes

 

# Lancer l'application
Vous pouvez lancer l'ensemble de l'application (Backend + Frontend + MongoDB + NGINX) en une seule commande:
```bash
docker compose -f docker-compose-prod.yml up -d --build
```
- `-d`: lance les conteneurs en arrière plan
- `--build`: Force la reconstruction des images (utile si vous avez modifié un `package.json`)
- `-f docker-compose-prod.yml`: pour lancer l'application en mode production sinon l'application est lancé en mode développement

L'application sera accessible sur : http://localhost:8080

# Commande utile
**Arrêter l'application**
```bash
docker compose -f docker-compose-prod.yml down
```

- `-f docker-compose-prod.yml`: pour fermer l'application en mode production

**Voir les logs d'un service**
```bash
docker logs -f backend
```
- `-f`: voir les logs en temps réel
- utile en cas de problème pour retrouver le service en panne