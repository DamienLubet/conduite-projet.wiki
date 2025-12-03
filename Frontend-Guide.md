# Stack Technique

- **Runtime**: Node.js
- **Framework**: Vite+React
- **Authentification**: JWT
- **Tests**: React Testing Library, Vitest

# Architecture & Structure

## Arborescences (./frontend/src/)

```
src/
├── api/         # Accès au backend
├── assets/      # Icônes
├── components/  # Composant utilisés pour la construction d'une page web
├── context/     # Authentification
├── routes/      # Redirection vers les pages correspondantes
├── styles/      # Fichier pour la mise en forme des composants
├── App.jsx      # Page par défaut du site
└── main.jsx     # Point d'entrée du site
```

# Authentification & Sécurité
L'authentification (avec React.FormEvent) empêche l'utilisation de mot de passe inférieur à 8 caractères.

**Composant Clés**
- `AuthContext`: Charge (ou enlève) le token dans la mémoire locale du navigateur.
- `Login` et `Register`: Gère la mise en forme des formulaires d'authentification, et l'envoi des inputs utilisateur à l'API.

# Test

Le projet utilise React Testing Library pour les tests.
Il n'est pas nécessaire de lancer le backend pour effectuer ces tests.

Les fichiers de tests sont stockés dans le même dossier que le fichier que l'on veut tester, avec la forme "<NomDuFichierTesté>.test.jsx".

Vous pouvez lancer les tests via la commande suivante depuis le répertoire frontend:
```bash
npm test
```

Vous pouvez voir le coverage des tests via la commande suivante depuis le répertoire frontend:
```bash
npm run coverage
```
