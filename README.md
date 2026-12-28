# TP4 DevOps : Maîtriser le CI/CD avec GitHub Actions : Du Code au Déploiement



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

## Screenshots

<img width="1489" height="642" alt="image" src="https://github.com/user-attachments/assets/6b7b2ef0-fe79-469b-981a-eba3e6b6d2f9" />

<img width="1480" height="589" alt="image" src="https://github.com/user-attachments/assets/2dc438a4-63f3-4785-a9fe-082c6969b996" />

