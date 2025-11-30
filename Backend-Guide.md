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
|-----------|-----------|-----------|-----------|-----------|
| `username` | String | Oui | Oui | Nom d'utilisateur unique |
| `email` | String | Oui | Oui | Format vérifié par Regex, stocké en minuscules et sans espaces |
| `password` | String | Oui | Non | Mot de passe hash stocké (bcrypt) |
| `timestamps` | Date | - | - | `createdAt` et `updatedAt` générés automatiquement |


## PROJECT

| Champ | Type | Requis | Référence| Description |
|-----------|-----------|-----------|-----------|-----------|
| `name` | String | Oui | - | Nom du projet|
| `description` | String | Non | - | Description du projet |
| `owner` | ObjectId | Oui | `User` | Créateur du projet |
| `members` | Array | Non | - | Liste des membres du projet |
| `members.userID` | ObjectId | - | `User` | ID du membre |
| `members.role` | String | - | - | Enum: `Scrum Master`, `Developer`, `Viewer`. (Défaut: `Developer`). |
| `timestamps` | Date | - | - | `createdAt` et `updatedAt` générés automatiquement |

## USERSTORY

| Champ | Type | Requis | Référence| Description |
|-----------|-----------|-----------|-----------|-----------|
| `number` | Number | Oui | - | Numéro de l'US |
| `title` | String | Oui | - | Titre de l'US |
| `description` | String | Non | - | Description de l'US |
| `priority` | String | - | - | Enum: `Low`, `Medium`, `High`. (Défaut: `Medium`. |
| `storyPoints` | Number | - | - | Story Point de l'US. (Défaut: 0) |
| `project` | ObjectId | - | `Project` | ID du projet lié à l'US |
| `sprint` | ObjectId | - | `Sprint` | ID du sprint auquel l'US est lié |
| `timestamps` | Date | - | - | `createdAt` et `updatedAt` générés automatiquement |

## TASK

| Champ | Type | Requis | Référence| Description |
|-----------|-----------|-----------|-----------|-----------|
| `number` | Number | Oui | - | Numéro de la tâche |
| `title` | String | Oui | - | Titre de la tâche |
| `description` | String | - | - | Description de la tâche |
| `status` | String | - | - | Enum: `To Do`, `In Progress`, `Done`. (Défaut: `To Do`. |
| `assignee` | ObjectId | - | `User` | ID de l'utilisateur assigné à la tâche |
| `userStory` | ObjectId | - | `UserStory` | ID de l'US lié à la tâche|
| `project` | ObjectId | - | `Project` | ID du projet lié à la tâche |
| `timestamps` | Date | - | - | `createdAt` et `updatedAt` générés automatiquement |

## SPRINT

| Champ | Type | Requis | Référence| Description |
|-----------|-----------|-----------|-----------|-----------|
| `number` | Number | Oui | - | Numéro du sprint |
| `name` | String | Oui | - | Titre du sprint |
| `description` | String | - | - | Description du sprint |
| `startDate` | Date | Oui | - | Début du sprint (Doit être < endDate) |
| `endDate` | Date | Oui | - | Fin du sprint |
| `status` | String | - | - | Enum: `planned`, `active`, `completed`. (Défaut: `planned`. |
| `project` | ObjectId | Oui | `Project` | ID du projet lié à la tâche |
| `timestamps` | Date | - | - | `createdAt` et `updatedAt` générés automatiquement |

## VERSION

| Champ | Type | Requis | Référence| Description |
|-----------|-----------|-----------|-----------|-----------|
| `project` | ObjectId | Oui | `Project` | ID du projet lié à la version |
| `tag` | String | Oui | - | Tag de la version, sans espace, unique par projet |
| `description` | String | - | - | Description de la release |
| `releaseDate` | Date | Oui | - | Date de la release |
| `sprint` | ObjectId | - | `Sprint` | ID du sprint lié à la version |
| `timestamps` | Date | - | - | `createdAt` et `updatedAt` générés automatiquement |

# Routes

La documentation des routes de l'API se trouve dans `./backend/client/rest.http`. De plus, avec l'extension Rest Client sur VSCode, vous avez la possiblité de tester directement les requêtes via le fichier.

# Tests

Le projet utilise Jest pour les tests.
Vous pouvez lancer les tests via la commande suivante depuis le répertoire backend:
```bash
npm test
```