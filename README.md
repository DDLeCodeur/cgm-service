# CGM Service

Capteur de glycemie continu (Continuous Glucose Monitor) pour la boucle fermée de gestion d'insuline.

## Description

Le CGM Service lit la glycemie depuis le Patient Simulator toutes les 5 minutes et expose un endpoint REST pour permettre aux autres services de consulter la derniere valeur.

## Endpoints

| Endpoint | Methode | Description |
|----------|---------|-------------|
| `/glucose` | GET | Retourne la derniere lecture de glycemie |
| `/health` | GET | Vérifie la santé du service |
| `/docs` | GET | Documentation Swagger |

## Configuration

Le service utilise Dynaconf pour la configuration. Les paramètres peuvent être surchargés via variables d'environnement préfixées par `CGM_`.

| Variable | Description | Defaut |
|----------|-------------|--------|
| `CGM_PATIENT_URL` | URL du Patient Simulator | settings.toml |
| `CGM_POLLING_INTERVAL` | Intervalle de polling (secondes) | 300 |
| `CGM_RATE_LIMIT` | Limite de requêtes | 20/minute |
| `CGM_FIRESTORE_DATABASE` | Nom de la base Firestore | patient-simulator-db |
| `CGM_CGM_CACHE_COLLECTION` | Collection Firestore pour le cache | cgm_cache |
| `CGM_CGM_CACHE_DOCUMENT_ID` | ID du document cache | latest |

## Développement

### Installation

    git clone https://github.com/VOTRE_USERNAME/cgm-service.git
    cd cgm-service
    uv sync

### Lancer le service

    uv run uvicorn main:app --reload

### Tests

    # Tests unitaires et integration
    uv run pytest tests/test_unit.py tests/test_integration.py -v

    # Tests E2E (service déployé)
    CGM_SERVICE_URL=$(gcloud run services describe cgm-service --region=europe-west1 --format='value(status.url)') uv run pytest tests/test_e2e.py -v

## Déploiement

    gcloud run deploy cgm-service \
      --source . \
      --region europe-west1 \
      --allow-unauthenticated \
      --set-env-vars="CGM_PATIENT_URL=$(gcloud run services describe patient-simulator --region=europe-west1 --format='value(status.url)')"

## Architecture

Le CGM Service communique avec le Patient Simulator pour lire la glycemie et utilise Firestore pour stocker le cache :

    ┌─────────────┐                          ┌───────────────────┐
    │ CGM Service │ ──── GET /status ──────> │ Patient Simulator │
    └──────┬──────┘                          └───────────────────┘
           │
           │ Polling 5min
           ▼
    ┌──────────────────┐
    │ Firestore        │
    │ Collection:      │
    │ cgm_cache        │
    │ Document: latest │
    └──────────────────┘

Le Bolus Controller utilise le CGM Service pour obtenir la glycemie :

    ┌─────────────────┐                      ┌─────────────┐
    │ Bolus Controller│ ──── GET /glucose ─> │ CGM Service │
    └─────────────────┘                      └──────┬──────┘
                                                     │
                                                     │ Read cache
                                                     ▼
                                              ┌──────────────┐
                                              │ Firestore    │
                                              │ cgm_cache    │
                                              └──────────────┘

**Architecture stateless** :
- Le cache est stocké dans Firestore (collection `cgm_cache`, document `latest`)
- Toutes les instances Cloud Run partagent le même cache
- Fallback sur appel direct au Patient Simulator si cache vide (cold start)
- Base de données : `patient-simulator-db` (même base que Patient Simulator)

## Technologies

- **Framework** : FastAPI (Python 3.11)
- **HTTP Client** : httpx avec retry (tenacity)
- **Configuration** : Dynaconf
- **Cache** : Google Cloud Firestore (stateless, partagé entre instances)
- **Déploiement** : Google Cloud Run (europe-west1)
- **Observabilite** : Cloud Logging

## Tests

| Type | Fichier | Nombre |
|------|---------|--------|
| Unitaires | test_unit.py | 9 |
| Integration | test_integration.py | 10 |
| E2E | test_e2e.py | 6 |
| **Total** | | **25** |
