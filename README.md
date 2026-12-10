# Esen-planner
# ESEN Planner

Application web de suivi des tâches et des échéances pour étudiants.

**Statut : projet en cours.**

## Fonctionnalités

- Ajouter, modifier et supprimer une tâche (titre, matière, échéance, priorité)
- Marquer une tâche comme terminée
- Filtrer par matière ou par statut
- Tableau de bord : tâches du jour, en retard, terminées

## Technologies

- Front-end : HTML, CSS, JavaScript
- Back-end : Node.js, Express
- Base de données : SQLite

## Installation

1. Cloner le dépôt : `git clone https://github.com/<ton-pseudo>/esen-planner.git`
2. Aller dans le dossier back-end : `cd esen-planner/backend`
3. Installer les dépendances : `npm install`
4. Lancer le serveur : `npm start`
5. Ouvrir `http://localhost:3000` dans le navigateur

## API

| Méthode | Route | Description |
| --- | --- | --- |
| GET | /api/tasks | Liste des tâches |
| POST | /api/tasks | Créer une tâche |
| PUT | /api/tasks/:id | Modifier une tâche |
| DELETE | /api/tasks/:id | Supprimer une tâche |

## Captures d’écran

Ajouter ici les captures du dossier `docs/screenshots/`.

## Feuille de route

- [ ] Authentification des utilisateurs
- [ ] Rappels par e-mail
- [ ] Mode sombre

## Auteur

Moemen Alaya, étudiant en Business Computing à l’ESEN.
