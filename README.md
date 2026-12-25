# \# DevOps TP - equipe1

# 

# !\[CI](https://github.com/ilalsafia/devops-tp-equipe1/actions/workflows/ci.yml/badge.svg)

# 

# \## Équipe et rôles

# \- A, Le Capitaine (application et Git) : Safia ILAL

# \- B, Le Maître des Conteneurs (Docker) : Salma SEGHROUCHNI

# \- C, Le Gardien du Pipeline (CI) : Yassine EL ANSARI

# \- D, L'Architecte du Cloud (Terraform) : Abderrahman BENNANI

# 

# \## Application (A)

# ```

# python -m venv .venv

# .venv\\Scripts\\activate

# pip install -r requirements.txt -r requirements-dev.txt

# pytest

# python app.py

# ```

# Routes : /health, /tasks, /metrics, /about

# 

# \## Docker (B)

# 

# Construire et lancer en local :

# 

# ```

# docker build -t tp-devops:local .

# docker compose up --build -d

# curl http://localhost:5000/health

# docker compose down



# ```

# 

# Prometheus : http://localhost:9090 (requête `up`).

# 

# Lancer l'image publiée :

# 

# ```

# docker pull ghcr.io/ilalsafia/devops-tp-equipe1:latest

# docker run --rm -p 5000:5000 ghcr.io/ilalsafia/devops-tp-equipe1:latest



# ```







# \## Pipeline CI/CD (C)

# quality + security → docker ; terraform ; puis docker + terraform → deploy

# \- quality : Ruff, pytest (couverture 70 %), Bandit, pip-audit

# \- security : Gitleaks (secrets) et Trivy (vulnérabilités)

# \- docker : construction et scan de l'image, publication depuis main

# \- terraform : format, validation et scan de l'infrastructure

# \- deploy : déploiement de test depuis main

# 

# \## Terraform (D)

# ```

# cd infra

# terraform init

# terraform apply -var image=ghcr.io/ilalsafia/devops-tp-equipe1:latest

# curl http://localhost:8080/health

# terraform destroy -var image=ghcr.io/ilalsafia/devops-tp-equipe1:latest

# ```

# 

# \## Difficultés rencontrées

# \- Fusion faite dans main au lieu de develop, puis conflits à résoudre.

# \- Faute dans la commande terraform fmt.

# \- Nom du dépôt terminé par un tiret, refusé par Docker.

## Endpoints API (Flask / Gunicorn)
L'application est une **API REST JSON** (pas d'interface HTML sur `/`, qui retourne donc `404 Not Found` par conception) :
- `GET /health` : vérification de santé (`200 OK`, `{"status":"ok"}`)
- `GET /tasks` : liste des tâches en JSON
- `POST /tasks` : ajout d'une tâche (`{"title":"..."}`)
- `PUT /tasks/<id>/done` : marque une tâche comme terminée
- `GET /metrics` : métriques au format Prometheus (`prometheus.yml` cible `app:5000` en Compose)
- `GET /about` : informations d'équipe (à vérifier après rebuild/push de l'image `latest` sur GHCR)

## Workspaces Terraform & validation locale
- Workspaces disponibles : `default`, `staging`, `production` (isolation par `var.environment` et `var.external_port`).
- Test `POST /tasks` sous PowerShell :
  `Invoke-RestMethod -Uri "http://localhost:8080/tasks" -Method Post -ContentType "application/json" -Body '{"title":"Test CD"}'`
