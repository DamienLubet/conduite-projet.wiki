# Stack Technique

- **Runtime**: Node.js
- **Framework**: Express.js, Mongoose
- **Base de donnée**: MongoDB
- **Authentification**: JWT, bcrypt
- **Tests**: Jest + Supertest

# Architecture & Structure

## Arborescences (./backend/src/)
```
src/
├── config/         # Configuration de la DB
├── controllers/    # Gestion des requêtes/réponses HTTP (Entrée/Sortie)
├── middleware/     # Fonctions intermédiaires (Auth, Validation, Rôles)
├── models/         # Schémas Mongoose
├── routes/         # Définition des endpoints API
├── services/       # Logique métier pure (Business Logic)
└── server.js       # Point d'entrée de l'application
```

# Authentification & Sécurité
L'authentification est gérée via `JWT` (JSON Web Tokens) stockés par le Frontend dans le `localStorage` du navigateur, et le mot de passe est haché via `bcrypt`

**Middlewares Clés**
- `requireAuth`: Vérifie si l'utilisateur est connecté. À placer sur toutes les routes protégées.
- `requireRole(role)` : Vérifie si l'utilisateur a les droits nécessaires dans le projet ("Scrum Master, "Developer", Viewer).
- `resolveProjectId` : Middleware utilitaire pour récupérer le projet associé au document (Tâche, User Story...) passé en paramètre de la route via son id.

# Schéma MongoDB

## USER

| Champ | Type | Requis | Unique | Description |
| :--- | :---: | :---: | :---: | :--- |
| `username` | String | ✅ | ✅ | Nom d'utilisateur unique |
| `email` | String | ✅ | ✅ | Doit être un format valide |
| `password` | String | ✅ | ❌ | Haché avec bcrypt |

## PROJECT

## USERSTORY

## TÂCHE

## SPRINT

## VERSION



# Routes

La documentation des routes de l'API se trouve dans `./backend/client/rest.http`. De plus, avec l'extension Rest Client sur VSCode, vous avez la possiblité de tester directement les requêtes via le fichier.

# Tests

Le projet utilise Jest pour les tests.
Vous pouvez lancer les tests via la commande suivante depuis le répertoire backend:
```bash
npm test
```