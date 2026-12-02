# GestEtud — MERN Stack

Application de gestion des étudiants développée avec la stack MERN :

- **MongoDB** — Base de données
- **Express.js** — Framework Backend
- **React.js** — Interface utilisateur
- **Node.js** — Environnement d'exécution

## Prérequis

- Node.js et npm
- MongoDB (ou Docker Desktop)
- Git

## 1. Lancer le projet sans Docker

### Terminal 1 : Backend

```bash
cd backend

# Créer le fichier .env à partir du modèle
# Sous Windows CMD :
copy .env.example .env

# Installer les dépendances
npm install

# Initialiser la base de données
npm run seed

# Démarrer le serveur Backend
npm run dev
```

API disponible sur :

http://localhost:5000/api

### Terminal 2 : Frontend

À la racine du projet :

```bash
npm install
npm run dev
```

Frontend disponible sur :

http://localhost:5173

## 2. Lancer le projet avec Docker

Assurez-vous que Docker Desktop est démarré.

À la racine du projet, exécutez :

```bash
# Construire les images et démarrer les conteneurs
docker compose up --build -d

# Initialiser la base de données
docker compose exec backend npm run seed

# Vérifier les conteneurs
docker compose ps
```

Frontend disponible sur :

http://localhost:8081

## 3. Identifiants de connexion

Compte administrateur initial :

- **Email :** `admin@est.ma`
- **Mot de passe :** `admin123`

**Important :** Ces identifiants sont destinés uniquement à l'environnement de démonstration. Changez le mot de passe avant toute utilisation en production.

## 4. Arrêter le projet Docker

```bash
docker compose down
```

Pour supprimer également les volumes et les données de la base :

```bash
docker compose down -v
```

**Attention :** Cette dernière commande supprime les données persistées dans les volumes Docker.

## Auteur

Projet de gestion des étudiants — MERN Stack.