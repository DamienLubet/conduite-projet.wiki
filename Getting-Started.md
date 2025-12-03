# Prérequis
- Docker (Linux) ou Docker Desktop (Windows, Mac)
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

 

# Lancement de l'application

Vous avez deux options selon votre besoin :

### Option A : Mode Production (Recommandé pour le déploiement)
Lance l'application optimisée (Backend + Frontend buildé + NGINX).

```bash
docker compose -f docker-compose-prod.yml up -d --build
```

### Option B : Mode Développement
Lance l'application avec le rechargement automatique (hot-reload) pour les développeurs.

```bash
docker compose up -d --build
```

- `-d`: Lance les conteneurs en arrière-plan (mode détaché).
- `--build`: Force la reconstruction des images (nécessaire après modification du package.json ou du .env).
- `-f` ...: Spécifie le fichier de configuration (Prod ou Dev).

**Accès à l'application** : http://localhost:{PORT}
Le port étant celui indiqué dans le .env précédemment

# Commande utile
**Arrêter l'application**

Pour le mode production:
```bash
docker compose -f docker-compose-prod.yml down
```

Pour le mode développement:
```bash
docker compose down
```


**Voir les logs d'un service**
Permet de diagnostiquer une panne (remplacez `backend` par `frontend`, `mongo` ou `reverseproxy`).
```bash
docker logs -f backend
```
- `-f`: voir les logs en temps réel
- utile en cas de problème pour retrouver le service en panne

## Dépannage (Troubleshooting)

Si vous rencontrez des problèmes lors du lancement de l'application, voici les solutions aux erreurs les plus courantes.

### 1. Erreur : "Port already in use" ou "Bind for ... failed"
**Symptôme :** Docker refuse de se lancer car le port 8080 (ou 27017) est déjà occupé.
**Solution :**
* Vérifiez que vous n'avez pas une autre instance de l'application qui tourne (ou un autre serveur Web/Mongo local).
* Arrêtez les processus qui utilisent ce port.
* Ou modifiez le port dans le fichier `.env` (variable `PORT`).

### 2. Erreur : "MongoNetworkError" ou connexion refusée
**Symptôme :** Le backend crash ou affiche une erreur de connexion à la base de données dans les logs.
**Solution :**
* Assurez-vous que la variable `MONGO_URI` dans votre `.env` est bien : `mongodb://mongo:27017` (et non `localhost`).
* Parfois, le conteneur Mongo met plus de temps à démarrer que le backend. Attendez quelques secondes, Docker devrait redémarrer le backend automatiquement.

### 3. Erreur : "502 Bad Gateway" (nginx)
**Symptôme :** Vous accédez à `localhost:8080` mais voyez une page d'erreur Nginx.
**Solution :**
* Cela signifie que Nginx fonctionne, mais qu'il n'arrive pas à contacter le Frontend ou le Backend.
* Vérifiez les logs du backend pour voir s'il a crashé :
    ```bash
    docker logs backend
    ```

### 4. Les modifications de code ne s'affichent pas
**Solution :**
* Si vous avez modifié le `package.json` ou ajouté une librairie, il faut reconstruire les images :
    ```bash
    docker compose up -d --build
    ```

### 5. Nettoyage complet (Option "nucléaire")
Si rien ne fonctionne et que vous voulez repartir sur des bases saines (attention, cela supprimera les volumes et donc les données de la BDD locale) :

```bash
# Tout arrêter et supprimer les volumes
docker compose down -v

# Supprimer les images et le cache non utilisé
docker system prune -a --volumes