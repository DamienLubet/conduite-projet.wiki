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

## Variables d'environnements

L'application utilise Docker Compose et nécessite des fichiers .env pour fonctionner. Vous devez créer 3 fichiers .env aux emplacements suivants avec un exemple chacun:

### À la racine du projet (`./.env`)
```bash
PORT=8080
VITE_API_URL=http://backend:8080
MONGO_URI=mongodb://mongo:27017
DB_NAME=M2CP
```

### Dans le dossier Backend (`./backend/.env`)
```bash
PORT=80
HOST=0.0.0.0
DB_NAME=M2CP
MONGO_URI=mongodb://mongo:27017
JWT_SECRET=votre_secret_super_securise_a_changer
JWT_EXPIRES_IN=1d
### Dans le dossier Frontend (`./frontend/.env`)


# Lancer l'application
Vous pouvez lancer l'ensemble de l'application (Backend + Frontend + MongoDB + NGINX) en une seule commande:
```bash
docker compose up -d --build
```
- `-d`: lance les conteneurs en arrière plan
- `--build`: Force la reconstruction des images (utile si vous avez modifié un `package.json`)

# Commande utile
**Arrêter l'application**
```bash
docker compose down
```

**Voir les logs d'un service**
```bash
docker logs backend
```