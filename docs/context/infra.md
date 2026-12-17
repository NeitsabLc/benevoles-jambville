# Infra — Bénévoles Jambville

> Fonctionnement général de la CI, des versions, des images et de la livraison.
> Dépôt public : machines, adresses, domaines, accès et état déployé sont dans la documentation
> d'exploitation privée (projet Infra Homelab), jamais ici.

## 01 Cycle complet

```text
branche ──PR──▶ CI ──squash──▶ main ──▶ PR Release Please ──fusion──▶ tag vX.Y.Z + GitHub Release
                                                                           │
                     ┌─────────────────────────────────────────────────────┘
                     ▼
     Publication des images de version : 5 images ▶ SBOM + provenance ▶ signature ▶ test par digest ▶ promotion GHCR
                     │
                     ▼ automatique
               RECETTE (dépôt de déploiement privé)
                     │
                     ▼ manuel : workflow de production du dépôt de déploiement + confirmation production-VERSION
               PRODUCTION
```

## 02 Intégration continue (sur chaque PR vers `main`)

| Workflow / job | Contrôle |
|---|---|
| Titre conventionnel | Titre de PR au format Conventional Commits (workflow réutilisable) |
| Qualite rapide | Version applicative, secrets (Trivy), refus des PHP vulnérables, image Playwright de la recette alignée sur le verrou npm, configuration Compose, audit npm |
| Betterleaks | Recherche de secrets dans l'historique |
| Tests applicatifs | Audits Composer et ImportMap, Liquibase, mapping Doctrine, assets, PHPStan, style, PHPUnit, Axe, Playwright |
| Image (matrice) | Construction et analyse Trivy de chaque image |
| Qualite et tests | Job de synthèse exigé par la protection de `main` |
| Verification de production (`production-smoke.yaml`) | Superposition Compose de production sur une installation isolée |

- Rapports Trivy publiés dans GitHub Security ; actions épinglées par SHA ; permissions en lecture par défaut.
- Dependabot : Composer, npm, GitHub Actions, images Docker.
  Composer : groupe `symfony`, puis groupe `outils-qualite` (PHP-CS-Fixer, PHPStan, PHPUnit ; développement, mineures et
  correctives), pour ne pas atteindre la limite de PR ouvertes ; un échec sur un outil retient tout le groupe.
- `PLAYWRIGHT_IMAGE` (`ci.yaml`) n'est pas utilisée par la CI : le testeur de recette y lance la suite `tests/recette/`. Dependabot ne la suit pas : `dependabot.yml` ignore donc `@playwright/*` et `playwright*`, montés à part (une fois par mois environ) dans une PR qui change aussi cette ligne ; y reporter la version et le digest d'index (`docker buildx imagetools inspect`), sinon le contrôle de la qualité rapide échoue.
- Une version tout juste publiée attend 3 jours avant d'être proposée (`cooldown`) ; les mises à jour de sécurité n'attendent pas.

### Garde d'auteur (`garde-auteur.yml`, sur chaque PR vers `main`)

Le contrôle `garde-auteur` vérifie qui a écrit et poussé la PR. Il admet :

- une PR du propriétaire dont aucun commit ni aucune poussée ne vient d'une App ; une PR de version ne change en plus
  que ses fichiers de version (liste en tête du workflow, à compléter si Release Please en suit un nouveau) ;
- une PR Dependabot Composer ou npm : commits signés, poussées de Dependabot seul, manifestes et verrous seuls ;
- une PR Dependabot d'actions ou d'images, sous les mêmes conditions sur ses fichiers : le contrôle reste rouge tant
  que le propriétaire ne l'a pas relancé (« Re-run jobs »), après relecture et juste avant de fusionner.

Il tourne sur `pull_request_target` : c'est la version de `main` qui s'exécute, sans récupérer ni lancer de code de la
PR ; toute sa logique est dans le YAML, testée par `tests/infrastructure/test_garde_auteur.py`. Une modification ne
prend donc effet qu'une fois fusionnée. Le rendre obligatoire se règle dans le ruleset de `main`, pas dans le dépôt.

Refus à prévoir : un commit ou une poussée du propriétaire (« Update branch » compris) sur une branche Dependabot, et
un commit de Dependabot repris sur une autre branche. Pour compléter une montée (par exemple un fichier que
Dependabot ne suit pas), reprendre le changement sur une branche neuve, avec des commits à son propre nom (après un `cherry-pick` :
`git commit --amend --reset-author`).
Un journal des poussées qui ne remonte pas à la création de la branche est aussi refusé : supprimer la branche puis la
recréer (Release Please recrée la sienne).

## 03 Versions (Release Please)

- Chaque fusion dans `main` lance **Préparer ou publier une version** (`release-please.yml`).
- Release Please ouvre ou actualise une PR de version ; elle met à jour `CHANGELOG.md`, `version.txt` et `app/src/VersionApplication.php`.
- La fusion de cette PR crée le tag `vX.Y.Z` et la GitHub Release. Ne jamais créer de tag à la main.
- `feat` → mineure, `fix` → corrective, `!` → majeure.

## 04 Images

| Image | Rôle |
|---|---|
| `benevole-jambville-php` | Application Symfony (PHP-FPM) et commandes de maintenance |
| `benevole-jambville-nginx` | Serveur web et assets compilés |
| `benevole-jambville-postgres` | PostgreSQL 18 et rôles limités |
| `benevole-jambville-liquibase` | Migrations du schéma |
| `benevole-jambville-backup` | Sauvegardes chiffrées |

- Publiées dans GHCR avec SBOM et provenance, signées sans clé (Cosign + OIDC GitHub).
- Toujours consommées **par digest** ; vérification : `make release-verify`.
- Une version existante se reteste et se repromeut en relançant **Publication des images de version** à la main.

## 05 Livraison

| Environnement | Déclenchement | Garde-fous |
|---|---|---|
| Recette | **Automatique** après la publication des images d'une release | Manifeste immuable (digests), migrations, contrôle HTTPS |
| Production | **Manuel** : workflow du dépôt de déploiement, version + saisie `production-VERSION` | Environnement GitHub protégé, sauvegarde avant migration (`release-backup-now`), vérification des signatures |

- Le déploiement est exécuté par le dépôt de déploiement privé, sur un runner auto-hébergé.
- Une release publiée ne prouve pas son déploiement : vérifier le manifeste et l'état réel.
- Jamais de données de `database/changelog/dev/` en recette ou en production.

## 06 Secrets

- Valeurs locales dans les fichiers d'environnement ignorés par Git ; modèles : `.env.example`, `app/.env.example`.
- CI : `RELEASE_PLEASE_TOKEN` (PR de version, tag, release) et `HOMELAB_DEPLOY_DISPATCH_TOKEN` (déclenchement de la recette) ;
  le `GITHUB_TOKEN` natif publie les images. Détail et droits minimaux : `GITHUB_SETUP.md`.
- Sauvegardes chiffrées avec une clé publique ; la clé privée reste hors des serveurs et des archives.
- Ne documenter que des noms de variables, jamais de valeurs.

## 07 Parcours sur la recette déployée

- `make test-recette` (`npm run test:recette`, dossier `tests/recette/`) rejoue des parcours connectés sur la recette : lecture des pages d'un bénévole, puis création, modification et suppression d'une présence à la journée.
- La suite **écrit puis nettoie** des données en recette : seules les présences du compte de contrôle en mars 2094 portant le repère « Contrôle recette automatique » sont supprimées, à la fin et même après un échec ; le nettoyage vérifie ensuite qu'il ne reste aucune présence du compte ce mois-là.
- Variables obligatoires, sans valeur par défaut : `RECETTE_URL`, `RECETTE_EMAIL`, `RECETTE_MOT_DE_PASSE`. L'URL doit être en HTTPS et son nom d'hôte contenir `recette` ; la suite refuse aussi de démarrer si `CI` est défini.
- Compte de contrôle, secrets et lancement sans saisie : documentation privée du dépôt de déploiement (`RECETTE.md`).
- Le compte de contrôle est dédié (rôle BENEVOLE), créé à la main en recette, jamais via `changelog/dev`.
- Lancée par `verificateur` en mode recette (`make test-recette`, une fois le déploiement automatique en recette terminé) avant une promotion ; jamais en production, jamais en CI, hors `test:browser`.
