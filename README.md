# Portfolio — Mathias Jarry

Portfolio d'une seule page pour un développeur full-stack. Les textes, les projets, les témoignages et les coordonnées sont **fictifs** : c'est un modèle de démonstration à remplacer par vos propres informations.

## Contenu de la page

- **En-tête** : navigation par ancres, menu mobile, bascule thème clair / sombre (choix gardé dans `localStorage`, sinon le thème du système).
- **Accueil** : présentation, fiche « En bref » et chiffres clés.
- **Sections** : À propos, Compétences, Parcours, Projets, Témoignages, Formation, Contact.
- **Projets** : filtres (Produits, Sites, Outils) et fiche détaillée de chaque projet dans une fenêtre `<dialog>`.
- **Contact** : formulaire validé dans le navigateur. Rien n'est envoyé : le message reste sur la page.
- **Version imprimable** : le bouton lance l'impression, avec une feuille de style dédiée qui masque la navigation et le formulaire.
- Barre de progression de lecture, lien d'évitement « Aller au contenu », respect de `prefers-reduced-motion`.

## Lancer en local

Aucune dépendance ni build : ouvrez `index.html` dans un navigateur, ou servez le dossier :

```bash
npx serve .
```

## Tests

Les tests unitaires utilisent le lanceur intégré à Node.js (version 20 ou plus) :

```bash
npm test
```

Ils vérifient `isValidEmail` dans `utils.js`.

## Fichiers

| Fichier | Rôle |
| --- | --- |
| `index.html` | Structure et contenu de la page |
| `style.css` | Thèmes clair et sombre, mise en page, impression |
| `script.js` | Menu, thème, filtres, fenêtre de projet, formulaire |
| `utils.js` | Fonctions testables (validation d'e-mail) |
| `utils.test.js` | Tests unitaires |
| `.github/workflows/deploy.yml` | Intégration et déploiement continus |

## Intégration et déploiement

Le workflow GitHub Actions lance `npm test` à chaque push et à chaque pull request vers `main` ou `preprod`. Si les tests passent, un push déploie le site par `rsync` sur SSH :

| Branche | Dossier sur le serveur |
| --- | --- |
| `main` | `/var/www/portfolio` |
| `preprod` | `/var/www/portfolio-preprod` |

Secrets à définir dans le dépôt GitHub : `SSH_PRIVATE_KEY`, `SSH_HOST` et `SSH_USER`.

Les fichiers de développement (`package.json`, `utils.js`, `*.test.js`, `.github/`) ne sont pas copiés sur le serveur.

## Personnaliser

Remplacez les textes de `index.html` : nom, rôle, parcours, projets (chaque fiche détaillée est dans le `<template>` de sa carte), témoignages et coordonnées. Les couleurs et les polices sont des variables CSS en haut de `style.css`.
