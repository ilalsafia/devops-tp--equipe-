# \# DevOps TP - equipe1

# 

[![CI-CD](https://github.com/ilalsafia/devops-tp-equipe1/actions/workflows/ci.yml/badge.svg)](https://github.com/ilalsafia/devops-tp-equipe1/actions/workflows/ci.yml)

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







## Pipeline CI/CD (C)

### Objectif du pipeline

Le pipeline GitHub Actions automatise l'intégration continue (CI) et le déploiement continu de test (CD) du projet :

- **Intégration continue** : exécution automatique des contrôles à chaque proposition de modification.
- **Tests automatisés** : vérification fonctionnelle de l'application Flask avec seuil de couverture minimal.
- **Qualité du code** : contrôle du style et des bonnes pratiques Python.
- **Sécurité** : détection des secrets, analyse statique du code, audit des dépendances et scan des vulnérabilités.
- **Conteneurisation** : construction, scan de sécurité et publication de l'image Docker sur GitHub Container Registry (GHCR).
- **Infrastructure** : validation syntaxique et sécuritaire des fichiers Terraform.
- **Déploiement de test** : vérification automatisée du démarrage du conteneur et de l'endpoint `/health`.

### Déclenchement du workflow

Le workflow `CI-CD` (`.github/workflows/ci.yml`) est déclenché selon les événements suivants :

| Événement | Branche(s) ciblée(s) | Jobs exécutés |
| :--- | :--- | :--- |
| `pull_request` | `develop`, `main` | `quality`, `security`, `terraform`, `docker` (build & scan uniquement) |
| `push` | `main` | Tous les jobs : `quality`, `security`, `terraform`, `docker` (avec publication GHCR), `deploy` |

- **Sur Pull Request (`develop` ou `main`)** : les contrôles de qualité, sécurité, validation Terraform, construction et scan Docker sont exécutés pour bloquer toute fusion non conforme.
- **Sur Push vers `main`** : en plus des contrôles précédents, l'image Docker est publiée sur `ghcr.io` et le job `deploy` exécute un déploiement temporaire de validation. Un simple `push` sur `develop` ne déclenche pas le workflow directement (il passe par les Pull Requests).

### Schéma du pipeline

```mermaid
flowchart LR
    Q["quality (Qualité)"] --> D["docker (Build & Scan Trivy)"]
    S["security (Sécurité)"] --> D
    T["terraform (Infrastructure)"] --> DEP

    D -->|"push sur main"| GHCR["Publication GHCR (SHA & latest)"]
    D --> DEP["deploy (Déploiement temporaire)"]

    DEP -->|"terraform apply + curl /health"| H["Vérification /health"]
    H -->|"if: always()"| CLEAN["terraform destroy (Nettoyage)"]

    classDef quality fill:#e3f2fd,stroke:#1565c0,color:#0d47a1;
    classDef security fill:#ffebee,stroke:#c62828,color:#b71c1c;
    classDef docker fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20;
    classDef infra fill:#fff3e0,stroke:#ef6c00,color:#e65100;
    classDef deploy fill:#f3e5f5,stroke:#6a1b9a,color:#4a148c;

    class Q quality;
    class S security;
    class D,GHCR docker;
    class T infra;
    class DEP,H,CLEAN deploy;
```

### Description des cinq jobs

| Job | Responsable | Objectif | Outils utilisés | Dépendances | Conditions d'exécution |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `quality` | Étudiant C | Vérifier la qualité, les tests, la couverture et la sécurité applicative | Python 3.11, `pip`, `ruff`, `pytest` (`--cov-fail-under=70`), `bandit`, `pip-audit` | Aucune | Tous les événements du workflow |
| `security` | Étudiant C | Détecter les secrets dans l'historique Git et les vulnérabilités du dépôt | `actions/checkout` (`fetch-depth: 0`), `gitleaks`, `trivy` (`fs`, `HIGH,CRITICAL`, `exit-code: 1`) | Aucune | Tous les événements du workflow |
| `docker` | Étudiant B | Construire l'image Docker, la scanner et la publier sur GHCR | `docker/setup-buildx-action`, `docker/build-push-action`, `trivy` (`image-ref`, `HIGH,CRITICAL`, `ignore-unfixed: true`, `exit-code: 1`) | `quality`, `security` | Build & scan sur tous les événements ; publication GHCR (`SHA` et `latest`) uniquement sur `push` vers `main` |
| `terraform` | Étudiant D | Vérifier le formatage, l'initialisation, la validité et la sécurité de `infra/` | `hashicorp/setup-terraform`, `terraform fmt -check`, `terraform init -backend=false`, `terraform validate`, `trivy` (`config`, `HIGH,CRITICAL`, `exit-code: 1`) | Aucune | Tous les événements du workflow |
| `deploy` | Étudiant D | Déployer temporairement l'image du commit, tester `/health` et nettoyer | `hashicorp/setup-terraform`, `terraform init`, `terraform apply`, `curl --fail http://localhost:8080/health`, `terraform destroy` (`if: always()`) | `docker`, `terraform` | Uniquement sur `push` vers `main` (déploiement éphémère de test, non permanent) |

### Outils de qualité et de sécurité

| Outil | Objectif | Type de problème détecté | Rôle dans la validation |
| :--- | :--- | :--- | :--- |
| **Ruff** | Linter Python rapide | Erreurs de syntaxe, imports inutilisés, non-respect des conventions PEP 8 | Bloque le commit local (Pre-commit) et le job `quality` |
| **Pytest & Coverage** | Exécution des tests unitaires et mesure de couverture | Régressions fonctionnelles, couverture insuffisante (< 70 %) | Garantit un socle minimal de tests avant toute fusion |
| **Bandit** | Analyse statique de sécurité (SAST) sur `app.py` | Failles de sécurité courantes dans le code Python | Empêche l'introduction de code applicatif vulnérable |
| **pip-audit** | Audit des dépendances Python (`requirements.txt`) | Vulnérabilités connues (CVE) dans les paquets installés | Vérifie la sûreté de la chaîne d'approvisionnement Python |
| **Gitleaks** | Détection de secrets | Clés API, mots de passe, jetons exposés dans les commits | Protège le dépôt contre les fuites de données sensibles |
| **Trivy** | Scanner de vulnérabilités et de mauvaise configuration | CVE (`HIGH`, `CRITICAL`) sur le système de fichiers, l'image Docker et Terraform | Bloque les images et configurations d'infrastructure à risque |

### Contrôles locaux avec Pre-commit

`pre-commit` permet d'exécuter automatiquement les vérifications avant chaque `git commit` afin de détecter les erreurs localement avant même l'envoi sur GitHub.

Installation et exécution manuelle :

```bash
pip install pre-commit
pre-commit install
pre-commit run --all-files
```

Hooks configurés dans `.pre-commit-config.yaml` :
- **Ruff** (`v0.8.4`, hook `ruff`) : vérifie la qualité du code Python sans correction automatique.
- **Gitleaks** (`v8.21.2`, hook `gitleaks`) : empêche de commiter des secrets ou identifiants.

### Gestion des dépendances avec Dependabot

Le fichier `.github/dependabot.yml` automatise la surveillance des mises à jour de dépendances :

- **Écosystèmes surveillés** : `pip` (dépendances Python à la racine `/`) et `github-actions` (actions du workflow).
- **Fréquence** : vérification hebdomadaire (`interval: weekly`).
- **Branche cible** : les Pull Requests de mise à jour ciblent `develop` (`target-branch: develop`).

Chaque mise à jour proposée par Dependabot reste soumise à l'exécution complète du pipeline CI et à la validation humaine avant fusion.

### Démonstration du pipeline rouge

Afin de valider l'efficacité des garde-fous mis en place, une démonstration contrôlée d'échec du pipeline a été réalisée :

1. Création d'une branche dédiée `test/rouge`.
2. Introduction volontaire d'un `import json` inutilisé dans le code.
3. Détection immédiate de l'erreur `F401` par Ruff et **refus du commit** par `pre-commit` en local.
4. Envoi exceptionnel du commit pour observer le comportement de la CI sur GitHub Actions.
5. **Échec du job `quality`** (Ruff) et **réussite du job `security`**, entraînant le blocage de la fusion vers `develop`.

*(Note : le contournement des hooks locaux ne doit jamais être utilisé dans le flux normal de développement ; il a servi uniquement à démontrer le blocage côté CI.)*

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
