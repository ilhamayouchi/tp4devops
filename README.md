# TP4 DevOps : pipeline CI/CD avec GitHub Actions

![CI/CD Pipeline](https://github.com/ilhamayouchi/tp4devops/actions/workflows/ci.yml/badge.svg)

API Express avec deux routes : `/` et `/health`.

## Pipeline
| Job | Rôle |
|---|---|
| `build` | Installation, vérification de syntaxe, artefact `build-info` |
| `test` | Téléchargement de l'artefact, vérification du secret, tests Jest |
| `deploy` | Déploiement simulé, uniquement sur un push vers `main` |

Secret requis : `DEPLOY_TOKEN`.

## Lancer en local
```bash
npm ci
npm test
npm start
```

## Auteur
Ilham Ayouchi
