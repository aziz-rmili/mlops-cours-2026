# Fichier : pipelines/Dockerfile
# Image « projet » du pipeline : le code du projet (src/), le contrat dataset.yaml,
# params.yaml, la suite Great Expectations (gx/) et les tests comportementaux du modèle,
# avec leurs dépendances figées.
# Contexte de build = RACINE du repo :
# docker build -f pipelines/Dockerfile --build-arg VERSION=1.1.0 \
#     -t localhost:5001/scoring-pipeline:1.1.0 .

FROM python:3.12-slim

WORKDIR /app

# 1. Installer les dépendances
COPY pipelines/requirements.txt /tmp/requirements.txt
RUN pip install --no-cache-dir --root-user-action=ignore -r /tmp/requirements.txt \
    && pip install --no-cache-dir --root-user-action=ignore --no-deps kfp==2.17.0

# 2. Copier le code et les contrats
COPY dataset.yaml params.yaml ./
COPY src/ src/
COPY gx/ gx/
COPY tests/ tests/
COPY pipelines/__init__.py pipelines/stage.py pipelines/

# 3. Configuration de l'environnement
ENV PYTHONPATH=/app \
    DATASET_CONFIG=/app/dataset.yaml \
    PYTHONUNBUFFERED=1 \
    DO_NOT_TRACK=true

ARG VERSION=dev

LABEL org.opencontainers.image.title="scoring-pipeline" \
      org.opencontainers.image.version="${VERSION}"
