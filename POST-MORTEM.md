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

