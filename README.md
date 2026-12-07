# Architecture Conteneurisée & Sécurité Applicative

CR380 Virtualisation, Polytechnique Montréal.

Déploiement et durcissement d'une infrastructure multi-tiers combinant Flask, le serveur WSGI Gunicorn et PostgreSQL sous Docker Compose.

## Présentation du projet (CR380 – Automne 2026)

* **Capsule vidéo de présentation (YouTube) :** [Regarder la présentation et la démonstration (14 min 44)](https://youtu.be/ilwhMW0IJzY)
* **Capsule vidéo de simulation dans le terminal PowerShell 7.6.10 (YouTube) :** [Regarder la simulation dans le terminal (5 min 55)](https://youtu.be/fMqA9sxFBAw)
* **Support de présentation (PDF) :** [CR380_Groupe08_Presentation.pdf](docs/CR380_Groupe08_Presentation.pdf)

### Équipe de réalisation – Groupe 8
* Catherine Brousseau
* Martin Nguetsop
* Mathieu Croisetière
* Michel Arno Toumfeu

**Enseignants :** Francis Wanko-Naa & Riadh Mansouri

## Prérequis

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (ou Docker Engine avec le plugin **Docker Compose v2**)
- Git
- **curl** (inclus sous Linux, macOS et Windows 10/11) ou **PowerShell** (`Invoke-RestMethod`) pour tester les routes HTTP de l'API
- Le port hôte **`8080`** libre (aucun autre service ou ancien conteneur ne doit déjà écouter sur `localhost:8080`)

*(Aucune installation locale de Python ou PostgreSQL n'est requise sur la machine hôte.)*

## Installation et démarrage

1. **Cloner le dépôt et accéder au répertoire :**
   ```bash
   git clone https://github.com/CR380-Groupe08/Architecture-Conteneurisee-Securite-Applicative.git
   cd Architecture-Conteneurisee-Securite-Applicative
   ```

2. **Créer le fichier `.env` depuis le gabarit :**
   ```bash
   # Linux / macOS / Git Bash
   cp .env.exemple .env

   # Windows (PowerShell)
   Copy-Item .env.exemple .env
   ```

3. **Personnaliser `POSTGRES_PASSWORD` (sécurité — prévention CWE-1392) :**
   Ouvrez `.env` et remplacez la valeur d'exemple `ChangerCeMotDePasse2026!` par un mot de passe unique de votre choix (sans espace autour du `=`).

   > **Pourquoi ne pas garder le mot de passe d'exemple ? (Facteur humain & CWE-1392)**  
   > À l'image des mots de passe par défaut sur les routeurs ou objets connectés, conserver une valeur publique issue d'un gabarit expose l'application à la vulnérabilité **CWE-1392 (*Use of Default Credentials*)** : toute personne ayant accès au dépôt connaîtrait l'identifiant d'accès à la base de données. Par mesure de sécurité, `app.py` bloque volontairement toute connexion SQL tant que `ChangerCeMotDePasse2026!` n'a pas été remplacé.

   > **À quel moment le mot de passe devient-il obligatoire ?**  
   > - **Sans mot de passe personnalisé :** la construction des images, le démarrage des conteneurs, l'isolation réseau (`backend_net`), l'exécution sous `appuser` et la reprise après crash (`restart: always`) fonctionnent.  
   > - **Dès qu'une connexion à PostgreSQL est requise :** la sonde de santé HTTP de `cr380-api` et les routes `GET /`, `POST /notes` et `GET /notes` exigent un mot de passe personnalisé valide.  
   > - **Gestion du volume `pgdata` :** PostgreSQL n'enregistre `POSTGRES_PASSWORD` qu'à la **première création** du volume `pgdata`. Si vous avez démarré la pile avant de personnaliser `.env`, réinitialisez le volume avec `docker compose down -v` avant de relancer.

4. **Construire et démarrer les conteneurs :**
   ```bash
   docker compose up -d --build
   ```
   > **En cas de conflit sur le port `8080` (`port is already allocated`) :**  
   > Repérez le conteneur qui occupe déjà le port et arrêtez-le avant de relancer la pile :
   > ```bash
   > docker ps --filter "publish=8080"
   > docker stop <NOM_OU_ID_DU_CONTENEUR>
   > ```
   > *(Vous pouvez aussi changer le port exposé sur l'hôte dans `docker-compose.yml`, par exemple `"8081:5000"`.)*

## Validation fonctionnelle et tests de sécurité

### 1. Santé des conteneurs et serveur WSGI Gunicorn
```bash
docker compose ps
docker logs cr380-api
```
- `cr380-api` et `cr380-db` doivent afficher le statut **`(healthy)`** (sondes HTTP sur `/` et `pg_isready` sur PostgreSQL).
- Les journaux confirment le démarrage de **Gunicorn** (processus maître + 2 *workers* sur le port interne `5000`, exposé sur `8080`).

### 2. Communication API et persistance des données

**Sous Linux / macOS / Git Bash (`curl`) :**
```bash
# Vérifier la connexion à PostgreSQL
curl http://localhost:8080/

# Insérer puis relire une note
curl -X POST http://localhost:8080/notes \
  -H "Content-Type: application/json" \
  -d '{"contenu": "Test de persistance CR380"}'
curl http://localhost:8080/notes

# Tester la survie des données après recréation des conteneurs
docker compose down
docker compose up -d
sleep 3
curl http://localhost:8080/notes
```

**Sous Windows (`PowerShell`) :**
*(Note : `curl` fonctionne directement sous PowerShell 7+, `cmd.exe` et Git Bash ; sous Windows PowerShell 5.1, `curl` est un alias de `Invoke-WebRequest`. Si vous utilisez `curl.exe` sous Windows, veillez à échapper les guillemets du JSON avec `\"` et à adapter les sauts de ligne ; `Invoke-RestMethod` ci-dessous évite ces contraintes d'échappement.)*
```PowerShell
# Vérifier la connexion à PostgreSQL
Invoke-RestMethod -Uri "http://localhost:8080/"

# Insérer puis relire une note
Invoke-RestMethod -Method Post -Uri "http://localhost:8080/notes" `
  -ContentType "application/json; charset=utf-8" `
  -Body '{"contenu": "Test de persistance CR380"}'
Invoke-RestMethod -Uri "http://localhost:8080/notes"

# Tester la survie des données après recréation des conteneurs
docker compose down
docker compose up -d
Start-Sleep -Seconds 3
Invoke-RestMethod -Uri "http://localhost:8080/notes"
```

### 3. Preuves de durcissement et d'auto-guérison
```bash
# Moindre privilège : doit retourner "appuser" (non-root)
docker inspect cr380-api --format='{{.Config.User}}'

# Isolation réseau : doit retourner "true" (base de données inaccessible depuis l'hôte)
docker network inspect architecture-conteneurisee-securite-applicative_backend_net --format='{{.Internal}}'

# Résilience (restart: always) : simuler un crash applicatif interne
docker exec -it cr380-api sh -c "kill 1"
docker compose ps
```
> **Notes d'exécution :**
> - Sous **Windows PowerShell 5.1**, `git` et `docker compose` écrivent leur progression sur le flux d'erreur standard (`stderr`), ce qui génère des encadrés rouges (`NativeCommandError`) sans affecter le succès des opérations.
> - **Encodage UTF-8 sous Windows PowerShell 5.1 :** si des caractères accentués ou symboles s'affichent mal (ex. `â€¦`), forcez l'UTF-8 dans la console avec `[Console]::OutputEncoding = [System.Text.Encoding]::UTF8` et conservez `; charset=utf-8` dans l'en-tête `-ContentType`.
> - Immédiatement après `kill 1`, `docker compose ps` affiche brièvement `cr380-api` à l'état `Up X seconds (health: starting)` le temps que la première sonde de santé HTTP valide le redémarrage.

## Arrêt et nettoyage

- **Arrêter les conteneurs en conservant les données :** `docker compose down`
- **Arrêter et supprimer le volume PostgreSQL :** `docker compose down -v`

## Démonstration dans le terminal
* **Poste hôte :** Windows 11 Pro (backend WSL2) — terminal **PowerShell 7**
* **Conteneurisation :** Docker Desktop (Docker Engine & Docker Compose v2)
[![Simulation pas à pas dans le terminal](docs/CR380_Groupe08_Simulation_Terminal.gif)](https://youtu.be/fMqA9sxFBAw)
*Cliquez sur l'animation pour ouvrir la démonstration complète en HD sur YouTube (5 min 55**).<br>
*Certains aspects sont ralentis pour améliorer le suivi.
