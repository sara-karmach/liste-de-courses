# 🛒 Ma Liste de Courses

## 📌 Présentation

**Ma Liste de Courses** est une application web développée avec React. Elle permet de créer et de gérer facilement une liste de courses quotidienne grâce à une interface moderne, simple et intuitive.

L'application offre une manière pratique d'organiser les articles à acheter, de les ajouter et de les supprimer selon les besoins.

## ✨ Fonctionnalités

- Ajouter un nouvel article à la liste.
- Supprimer un article de la liste.
- Ajouter un article en cliquant sur le bouton ou en appuyant sur la touche Entrée.
- Afficher automatiquement le nombre total d'articles.
- Afficher un message lorsque la liste est vide.
- Empêcher l'ajout d'articles vides.
- Mettre à jour la liste automatiquement après chaque modification.

## 🛠️ Technologies utilisées

- **React.js** : création de l'interface utilisateur.
- **JavaScript (ES6+)** : gestion des fonctionnalités et des événements.
- **CSS3** : mise en forme et design de l'application.
- **React Hooks (useState)** : gestion des états de l'application.
- **HTML5** : structure de la page.

## ⚙️ Fonctionnement

L'application utilise le Hook `useState` de React pour gérer deux états principaux :

- `article` : stocke le texte saisi dans le champ de saisie.
- `courses` : contient la liste des articles ajoutés.

Les fonctions principales sont :

- `ajouterArticle()` : ajoute un nouvel article à la liste après vérification.
- `supprimerArticle(index)` : supprime un article selon sa position dans la liste.
- `gererClavier(e)` : permet d'ajouter un article en appuyant sur la touche Entrée.

Le nombre d'articles est actualisé automatiquement à chaque ajout ou suppression.

## 🚀 Installation et lancement

1. Cloner le dépôt GitHub :

   ```bash
   git clone URL_DU_DEPOT
   ```

2. Accéder au dossier du projet :

   ```bash
   cd nom-du-projet
   ```

3. Installer les dépendances :

   ```bash
   npm install
   ```

4. Lancer l'application :

   ```bash
   npm run dev
   ```

## 🎯 Objectif du projet

Ce projet a été réalisé dans le but de pratiquer React et de mieux comprendre la gestion des états avec `useState`, les événements, les fonctions et la manipulation dynamique des listes.

---

**Développé avec ❤️ en utilisant React.js**
