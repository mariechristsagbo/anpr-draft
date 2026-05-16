# ANPR Draft

Prototype backend de reconnaissance automatique de plaques d'immatriculation (ANPR). Le projet combine un modèle YOLO pour détecter les plaques et PaddleOCR pour lire le texte, puis expose le pipeline via une API FastAPI.

Le dépôt contient aussi une première couche métier PostgreSQL/SQLAlchemy pour gérer des véhicules, caméras, détections, alertes, utilisateurs et véhicules volés.

## Fonctionnalités

- Détection de plaques sur image avec Ultralytics YOLO.
- Reconnaissance OCR du texte de la plaque avec PaddleOCR.
- Nettoyage du texte reconnu et fusion des zones OCR multiples.
- API HTTP `POST /recognise` recevant une image encodée en base64.
- Modèles SQLAlchemy pour détections, véhicules, caméras, alertes, utilisateurs et véhicules volés.
- Scripts d'initialisation PostgreSQL et données de démonstration.
- Dockerfile pour lancer l'API dans un conteneur.

## Structure du projet

```text
.
+-- anpr/                  # Pipeline ANPR: détection, OCR, orchestration
|   +-- best.pt            # Modèle YOLO local pour la détection de plaques
|   +-- detection.py       # Détection des plaques
|   +-- recognition.py     # OCR et nettoyage du texte
|   +-- fastanpr.py        # Façade principale FastANPR
+-- models/                # Modèles SQLAlchemy métier
+-- alembic/               # Configuration des migrations
+-- tests/                 # Images de test et scripts de test
+-- api.py                 # Application FastAPI
+-- database.py            # Configuration SQLAlchemy/PostgreSQL
+-- init_db.py             # Création des tables et données initiales
+-- setup_postgres.sh      # Aide à la création de la base locale
+-- requirements.txt       # Dépendances Python principales
+-- Dockerfile             # Image de l'API
```

## Prérequis

- Python 3.11 recommandé.
- PostgreSQL si vous voulez utiliser la couche base de données.
- Un environnement avec suffisamment de mémoire pour charger YOLO et PaddleOCR.
- GPU CUDA optionnel. Par défaut, l'API utilise le CPU.

## Installation locale

1. Créer un environnement virtuel:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

2. Installer les dépendances:

```bash
pip install -r requirements.txt
```

3. Créer la configuration locale:

```bash
cp env.example .env
```

4. Adapter `DATABASE_URL` et les autres variables dans `.env` si nécessaire.

## Lancer l'API

```bash
python api.py
```

L'API démarre par défaut sur:

```text
http://localhost:8000
```

La documentation interactive FastAPI est disponible sur:

```text
http://localhost:8000/docs
```

## Utilisation de l'API

Endpoint principal:

```http
POST /recognise
Content-Type: application/json
```

Corps attendu:

```json
{
  "image": "BASE64_DE_L_IMAGE"
}
```

La valeur `image` doit être le contenu base64 brut de l'image, sans préfixe `data:image/...;base64,`.

Exemple de génération du payload:

```bash
python -c "import base64, json; print(json.dumps({'image': base64.b64encode(open('tests/images/image001.jpg', 'rb').read()).decode()}))" > payload.json
```

Exemple d'appel:

```bash
curl -X POST http://localhost:8000/recognise \
  -H 'Content-Type: application/json' \
  --data @payload.json
```

Réponse typique:

```json
{
  "number_plates": [
    {
      "det_box": [120, 80, 240, 130],
      "det_conf": 0.91,
      "rec_poly": [[125, 85], [235, 85], [235, 125], [125, 125]],
      "rec_text": "AB123CD",
      "rec_conf": 0.88
    }
  ]
}
```

## Base de données

Le projet utilise SQLAlchemy avec PostgreSQL. L'URL par défaut est:

```text
postgresql://anpr_user:anpr_password@localhost:5432/anpr_db
```

Pour configurer une base locale PostgreSQL:

```bash
./setup_postgres.sh
```

Puis initialiser les tables et les données de démonstration:

```bash
python init_db.py
```

Le script crée notamment:

- un utilisateur administrateur par défaut;
- quelques caméras d'exemple;
- quelques véhicules d'exemple.

Changez les identifiants par défaut avant tout usage hors développement.

## Docker

Construire l'image:

```bash
docker build -t anpr-draft .
```

Lancer l'API:

```bash
docker run --rm -p 8000:8000 --env-file .env anpr-draft
```

## Tests et scripts de vérification

Le dossier `tests/images` contient des images d'exemple, et `tests/results` contient des sorties annotées.

Un script de traitement manuel est disponible:

```bash
python tests/test.py --input tests/images --output tests/results
```

Les tests automatisés chargent les modèles de détection et OCR. Selon l'environnement, il peut être nécessaire d'ajouter des dépendances de test comme `pytest`, `pytest-asyncio`, `opencv-python` et `python-Levenshtein`.

## Variables d'environnement

Les principales variables sont documentées dans `env.example`:

- `DATABASE_URL`: connexion PostgreSQL.
- `SECRET_KEY`, `ALGORITHM`, `ACCESS_TOKEN_EXPIRE_MINUTES`: configuration prévue pour l'authentification.
- `API_HOST`, `API_PORT`, `DEBUG`: configuration API prévue.
- `SQL_DEBUG`: affichage des requêtes SQL.
- `UPLOAD_DIR`, `MAX_FILE_SIZE`: stockage de fichiers.
- `SMTP_*`: configuration mail prévue pour les alertes.
- `REDIS_URL`: cache prévu.

## État actuel du projet

Le pipeline de reconnaissance est présent et exposé via FastAPI. La couche métier SQLAlchemy est déjà modélisée, mais toutes les fonctionnalités ne sont pas encore branchées dans l'API.

Points à finaliser ou vérifier avant production:

- persistance des détections en base lors des appels `/recognise`;
- endpoints CRUD pour véhicules, caméras, alertes et véhicules volés;
- authentification et autorisation des utilisateurs;
- migrations Alembic complètes;
- stockage sécurisé des images et secrets;
- robustesse de l'API face aux images invalides ou trop volumineuses;
- couverture de tests reproductible dans un environnement CI.

## Licence

Aucune licence n'est définie dans ce dépôt pour le moment.
