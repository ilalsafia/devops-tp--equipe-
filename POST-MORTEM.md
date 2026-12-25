# Compte rendu de la panne

## Chronologie (24/12/2026, heures des captures)

- 20:43:10 : application en marche, up = 1

- 20:43:36 : panne après docker compose stop app, up = 0

- 20:43:49 : réparation avec docker compose start app

- 20:44:01 : service rétabli, up = 1

## A, Le Capitaine

J'ai coordonné l'atelier. Après l'arrêt du conteneur app, Prometheus affichait up = 0.

J'ai relancé le service avec `docker compose start app`, puis vérifié que up est revenu à 1.

Cet exercice montre que la supervision permet de détecter une panne et de confirmer la réparation.

## Étudiant B (Docker)

J'étais responsable de Docker : Dockerfile multi-stage avec utilisateur non-root et healthcheck, Docker Compose, Prometheus et job docker de la CI. Le scan Trivy bloquait sur des paquets Python ; j'ai supprimé pip, setuptools et wheel de l'image finale. Pendant la panne simulée, l'arrêt du service app fait passer la métrique up de 1 à 0, et son redémarrage la ramène à 1. Pour le retour arrière, j'ai déployé l'image de la version v1.0.0 avec Terraform sur le port 8082, car le 8080 était déjà occupé.

## Étudiant C — Yassine EL ANSARI
### Intégration continue et surveillance

En tant que responsable de l'intégration continue, j'ai configuré les jobs `quality` et `security` dans GitHub Actions, ainsi que `pre-commit` et Dependabot. Ces contrôles automatisent la vérification du code (Ruff, Pytest avec un seuil de 70 %, Bandit, pip-audit, Gitleaks et Trivy) avant toute fusion. J'ai également validé ce mécanisme de blocage grâce à la branche `test/rouge`.

Côté supervision, Prometheus (port 9090) interroge la cible `app:5000` toutes les 5 secondes via le job `tp-app`. La requête `up{job="tp-app"}` indique la réussite (`up = 1`) ou l'échec (`up = 0`) de la collecte des métriques de la cible, l'intervalle de 5 secondes permettant de détecter rapidement un changement d'état.

D'après les observations consignées par l'équipe le 24/12/2026, 13 secondes se sont écoulées entre la détection de la panne (20:43:36) et le lancement de la réparation (20:43:49), puis 12 secondes jusqu'au rétablissement observé (20:44:01), soit 25 secondes entre les deux captures d'état.

Cet exercice montre que l'intégration continue et la surveillance en exécution sont complémentaires. Pour aller plus loin, il serait pertinent d'ajouter une alerte automatique lorsque `up = 0` et une surveillance continue de l'endpoint `/health`.

## Retour arrière — Étudiant D (L'Architecte du Cloud)

Dans le cadre de la phase 8, après la simulation de panne et le retour à la normale via Docker Compose, j'ai assuré le retour arrière (*rollback*) vers la release `v1.0.0` avec Terraform :

- **Récupération du commit exact** de la release via `git fetch --tags` puis `git rev-list -n 1 v1.0.0` (SHA : `96e4527d78e18e91f842c2d28d12413311464674`).
- **Déploiement avec Terraform** sur le workspace `default` en ciblant explicitement l'image taguée par ce SHA (`ghcr.io/ilalsafia/devops-tp-equipe1:96e4527d78e18e91f842c2d28d12413311464674`), après un `docker compose down`.
- **Vérification** : le conteneur a démarré sur le port `8080` et l'endpoint `/health` a répondu correctement (`404` normal sur `/` car l'application expose `/health` et `/metrics`).
- **Nettoyage** : suppression complète de l'environnement de test avec `terraform destroy` en utilisant la même variable d'image.
- **Difficulté rencontrée** : lors du premier `terraform apply`, le placeholder `<SHA_V1_0_0>` a provoqué une erreur `invalid reference format` côté Docker ; l'utilisation d'une variable PowerShell (`$SHA`) avec le vrai hash a résolu le problème.
