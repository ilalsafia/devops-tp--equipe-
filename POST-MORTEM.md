\## Chronologie (24/12/2026, heures des captures)

\- 20:43:10 : application en marche, up = 1

\- 20:43:36 : panne après docker compose stop app, up = 0

\- 20:43:49 : réparation avec docker compose start app

\- 20:44:01 : service rétabli, up = 1



\## A, Le Capitaine

J'ai coordonné l'atelier. Après l'arrêt du conteneur app, Prometheus affichait up = 0.

J'ai relancé le service avec `docker compose start app`, puis vérifié que up est revenu à 1.

Cet exercice montre que la supervision permet de détecter une panne et de confirmer la réparation.


## Étudiant B (Docker)

J'étais responsable de Docker : Dockerfile multi-stage avec utilisateur non-root et healthcheck, Docker Compose, Prometheus et job docker de la CI. Le scan Trivy bloquait sur des paquets Python ; j'ai supprimé pip, setuptools et wheel de l'image finale. Pendant la panne simulée, l'arrêt du service app fait passer la métrique up de 1 à 0, et son redémarrage la ramène à 1. Pour le retour arrière, j'ai déployé l'image de la version v1.0.0 avec Terraform sur le port 8082, car le 8080 était déjà occupé.

### Retour arrière — Étudiant D (L'Architecte du Cloud)

Dans le cadre de la phase 8, après la simulation de panne et le retour à la normale via Docker Compose, j'ai assuré le retour arrière (*rollback*) vers la release `v1.0.0` avec Terraform :

- **Récupération du commit exact** de la release via `git fetch --tags` puis `git rev-list -n 1 v1.0.0` (SHA : `<SHA>`).
- **Déploiement avec Terraform** sur le workspace `default` en ciblant explicitement l'image taguée par ce SHA (`ghcr.io/ilalsafia/devops-tp-equipe1:<SHA>`), après un `docker compose down`.
- **Vérification** : le conteneur a démarré sur le port `8080` et l'endpoint `/health` a répondu correctement (`404` normal sur `/` car l'application expose `/health` et `/metrics`).
- **Nettoyage** : suppression complète de l'environnement de test avec `terraform destroy` en utilisant la même variable d'image.
- **Difficulté rencontrée** : lors du premier `terraform apply`, le placeholder `<SHA_V1_0_0>` a provoqué une erreur `invalid reference format` côté Docker ; l'utilisation d'une variable PowerShell (`$SHA`) avec le vrai hash a résolu le problème.