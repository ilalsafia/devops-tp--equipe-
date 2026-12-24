\## Chronologie (24/12/2026, heures des captures)

\- 20:43:10 : application en marche, up = 1

\- 20:43:36 : panne après docker compose stop app, up = 0

\- 20:43:49 : réparation avec docker compose start app

\- 20:44:01 : service rétabli, up = 1



\## A, Le Capitaine

J'ai coordonné l'atelier. Après l'arrêt du conteneur app, Prometheus affichait up = 0.

J'ai relancé le service avec `docker compose start app`, puis vérifié que up est revenu à 1.

Cet exercice montre que la supervision permet de détecter une panne et de confirmer la réparation.

