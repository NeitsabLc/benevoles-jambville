# Décisions — Bénévoles Jambville

> Choix durables et leçons apprises. Chaque entrée précise son motif ;
> une nouvelle décision remplace explicitement l'ancienne au lieu de s'y ajouter.
> Dates : premier commit qui introduit ou formalise la décision.

## 01 Décisions

| Date | Décision | Motif |
|---|---|---|
| 2026-08-10 | Liquibase possède le schéma ; Doctrine ne sert qu'au mapping et aux requêtes | Une seule chaîne de migration, relisible en SQL |
| 2026-08-10 | Un changeset appliqué est immuable ; sauvegarde avant toute migration durable | Rejouabilité et retour arrière |
| 2026-08-10 | Bases de test dédiées et recréables ; une base métier n'est jamais une cible de test destructive | Protéger les données réelles |
| 2026-09-28 | GitHub est la forge de référence ; `CONTRIBUTING.md` définit le cycle vers `main` | Un seul flux de revue |
| 2026-09-28 | Release Please et images signées par digest | Livraison traçable |
| 2026-09-29 | Une présence à la journée ne crée pas de couchage et est exclue du rooming | Ne pas réserver de lit inutile |
| 2026-09-30 | Totaux alimentaires toujours sans noms | Minimiser l'exposition de données pouvant relever de la santé |
| 2026-10-22 | Contrôleurs fins ; règles métier et contrôles d'accès côté serveur | Testabilité, sécurité |
| 2026-10-22 | Les détails privés de production appartiennent au projet Infra Homelab | Dépôt public |
| 2026-10-28 | Pas de double authentification locale, par exception à la règle commune ; l'authentification basculera à terme sur le SSO SGDF | Éviter un second mécanisme appelé à disparaître |
| 2026-10-28 | Code, tables et colonnes en français, par exception à la règle commune (code en anglais) | Vocabulaire métier SGDF entièrement français |
| 2026-12-06 | Images PHP, nginx, PostgreSQL et Liquibase : paquets système rafraîchis via l'argument `OS_PACKAGE_REFRESH`, daté du jour par la CI et la publication (le cache de construction ne rejoue plus une ancienne mise à jour) | Une image épinglée par digest n'embarque pas les correctifs Debian ou Alpine publiés après |
| 2026-11-28 | Contrôle `garde-auteur` sur chaque PR vers `main` : seuls passent le propriétaire (sans commit ni poussée d'une App) et Dependabot sur ses fichiers ; actions et images après relance par le propriétaire ; toute la logique reste dans le YAML du workflow, qui ne récupère aucun code | Une PR n'est fusionnable que si son origine est établie ; un script ou une action du dépôt ferait dépendre le contrôle de fichiers qu'il contrôle |
| 2026-12-08 | Les navigateurs de test sont installés sur le runner par le paquet Playwright verrouillé (`playwright install --with-deps`) ; plus d'image Playwright en CI | Dependabot ne montait pas l'image avec le paquet : chaque montée échouait et ne pouvait pas être fusionnée sans reprise |
| 2026-12-13 | `ci.yaml` garde une ligne `PLAYWRIGHT_IMAGE` (digest d'index, version du `@playwright/test` verrouillé), que la CI n'utilise pas mais que le testeur de recette lit ; `tests/infrastructure/test_image_playwright.py` exige sa présence et l'alignement sur le verrou | Sans elle, le testeur de recette refuse la version et elle ne part pas seule en production ; contrepartie : une montée Dependabot de Playwright reste rouge jusqu'à la reprise de la ligne sur une branche du propriétaire |
| 2026-12-16 | Tous les composants Symfony restent dans la série d'`extra.symfony.require` : la section `conflict` de `app/composer.json` refuse la série suivante pour chacun, indirects compris ; `tests/infrastructure/test_serie_symfony.py` le vérifie | Dependabot résout sans le plugin Flex et mélangeait 8.1 et 8.2 ; les correctifs de la série passent toujours ; changer de série se fait en une fois (contraintes directes, `extra.symfony.require`, `conflict`) ; contrepartie : une montée Dependabot qui ajoute un composant Symfony échoue en CI et se reprend sur une branche du propriétaire, avec sa ligne `conflict` |

## 02 Leçons apprises

> Chaque bug qui a coûté du temps devient une règle.

| Ce qui a cassé | Correction | Règle retenue |
|---|---|---|
| La CI échouait au téléchargement du pilote PostgreSQL depuis Maven Central (429 puis 404 sur les runners, 13/12) | Pilote pris sur `jdbc.postgresql.org` par `ADD --checksum`, comme Campement et Scout Market | Tout fichier téléchargé à la construction vient de sa source officielle et est vérifié par empreinte (`ADD --checksum`) |
| Les migrations Liquibase n'étaient pas embarquées dans l'image (#59) | Ajout des changelogs à l'image Liquibase | Le test de l'image par digest applique les migrations avant toute promotion |
| Purges et sauvegardes lancées comme services permanents (#46, #49) | Exécution en tâche ponctuelle | Toute tâche planifiée est ponctuelle et rend un code de sortie contrôlé |
| Image PHP vulnérable (CVE PHP 8.4, #75) | Image épinglée par digest, refus des versions vulnérables en CI | La CI refuse une image PHP antérieure à la version corrigée |
| Betterleaks échouait faute d'environnement propagé (#55) | Environnement transmis au job | Les outils de sécurité de la CI sont testés sur une PR avant d'être rendus obligatoires |
| La relance manuelle de **Publier** (version existante) ne déclenchait jamais la recette : `publier-candidat` sauté en `workflow_dispatch`, saut propagé aux jobs suivants (25/11/2026) | `promouvoir-version` et `deployer-recette` conditionnés par `needs.<job>.result == 'success'` et `!cancelled()` | Tout job situé après un job sauté volontairement porte une condition explicite : `needs.<job>.result == 'success'` pour chaque dépendance directe, et `!cancelled()` |
