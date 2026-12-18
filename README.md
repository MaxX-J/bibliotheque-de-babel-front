# La Bibliothèque de Babel : application web

[![CI](https://github.com/MaxX-J/bibliotheque-de-babel-front/actions/workflows/ci.yml/badge.svg)](https://github.com/MaxX-J/bibliotheque-de-babel-front/actions/workflows/ci.yml)

Le front de ma bibliothèque de Babel : on y lit les pages, on cherche un texte ici et sur tout le réseau, et un membre garde ses trouvailles (marque-pages, collections, annotations, liens courts).

Il parle à la **porte application** (`/api/v1/app`) du serveur Laravel : [MaxX-J/bibliotheque-de-babel](https://github.com/MaxX-J/bibliotheque-de-babel). Le contrat d'API (`openapi.yaml`, v1.1.0) est le même qu'en R5.06.

Projet fil rouge BUT MMI 3, module R5.05 (développement front avancé).

## Technologies

- Angular 22 (composants autonomes, signals, Signal Forms)
- TypeScript 6
- Tailwind CSS 4
- Vitest pour les tests
- Laravel Echo et pusher-js pour le temps réel (Laravel Reverb côté serveur)

## Prérequis

| Outil         | Version                                | Vérifier                                     |
| ------------- | -------------------------------------- | -------------------------------------------- |
| Node.js       | 22.22 ou plus, ou 24.15 ou plus        | `node -v`                                    |
| Angular CLI   | 22.3 ou plus                           | `ng version` (`npm install -g @angular/cli`) |
| L'API Laravel | qui tourne sur `http://localhost:8000` | voir ci-dessous                              |

## Installer

```bash
git clone https://github.com/MaxX-J/bibliotheque-de-babel-front.git
cd bibliotheque-de-babel-front
npm install
```

## Lancer

1. **L'API**, dans le dossier du serveur Laravel (voir son README pour la première installation) :

   ```bash
   php artisan serve                  # API sur http://localhost:8000
   php artisan reverb:start --debug   # WebSocket sur le port 8081
   php artisan queue:work             # recherche sur le réseau
   ```

   Le serveur autorise déjà l'origine `http://localhost:4200` (variable `CORS_ALLOWED_ORIGINS` de son `.env`).

2. **Le front**, dans ce dossier :

   ```bash
   ng serve
   ```

   puis ouvrir <http://localhost:4200>.

## Commandes utiles

| Commande               | Rôle                                                       |
| ---------------------- | ---------------------------------------------------------- |
| `ng serve`             | serveur de développement, recharge à chaque enregistrement |
| `ng build`             | compilation de production dans `dist/`                     |
| `ng test`              | tests Vitest                                               |
| `npm run format`       | formate le code (Prettier, classes Tailwind rangées)       |
| `npm run format:check` | vérifie le formatage sans rien modifier, comme la CI       |

## Façon de travailler

- **Issues** : chaque morceau de travail est écrit dans une [issue](https://github.com/MaxX-J/bibliotheque-de-babel-front/issues), rattachée au jalon _Rendu R5.05_ et étiquetée par priorité du cahier des charges (indispensable, important, bonus).
- **Branches** : une branche par fonctionnalité (`feat/…`, `fix/…`, `docs/…`, `chore/…`, `ci/…`), jamais de travail direct sur `main`.
- **Pull requests** : chaque branche arrive sur `main` par une pull request décrite, qui ferme son issue avec `Closes #12`. La CI vérifie formatage, compilation et tests avant la fusion.
- **Commits** : petits, un changement par commit, au format `type: description` (`feat`, `fix`, `docs`, `style`, `test`, `chore`, `ci`).
- **Rien de trop** : `node_modules`, `dist` et les fichiers `.env` sont ignorés depuis le premier commit. Aucun secret dans le front : tout ce qui part dans le navigateur est public (la clé Reverb l'est, le secret Reverb reste sur le serveur).
