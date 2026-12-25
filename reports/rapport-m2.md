# Rapport comparatif — Kubeflow Pipelines vs Airflow (Lab 2)

**Binôme :** Travail individuel · **Date :** 25/12/2026 · **Machine :** AMD Ryzen 5 3550H, 6 CPU, 9.7 GiB RAM, Ubuntu 24.04.4 LTS sous WSL2 · **Dataset :** german-credit

## 1. Contexte

Ce laboratoire compare deux orchestrateurs pour un pipeline de scoring de crédit basé sur le dataset German Credit (1000 lignes). Le pipeline comporte six étapes : ingestion, validation, préparation des caractéristiques, entraînement, évaluation et enregistrement du modèle. Les tâches s'exécutent dans Kubernetes avec la même image Docker scoring-pipeline:1.0.0. La logique métier et les scripts Python sont partagés ; seule leur orchestration change. Kubeflow Pipelines (KFP) utilise des composants et des artefacts typés, tandis qu'Airflow utilise un DAG et des KubernetesPodOperator.

## 2. Résultats quantitatifs

| Mesure | KFP | Airflow |
|---|---|---|
| Installation de zéro (min) | Non mesuré | Non mesuré |
| Temps jusqu'au premier run réussi (min) | Non mesuré | Non mesuré |
| Durée d'un run complet (min) | Non mesurée | 2 min 47 s |
| Relance avec les mêmes paramètres (min) | Non mesurée | Non mesurée |
| Hot-reload : modifier un step et voir le résultat (min) | Non testé | Non testé |
| Lignes de code propres à l'orchestrateur | Environ 97 lignes pour le pipeline | 72 lignes pour le DAG |
| Mémoire consommée par l'outil (Go, docker stats) | Non isolée : KFP tourne dans le cluster Kubernetes | Environ 1,83 Go pour les conteneurs Airflow |

L'image Docker commune occupe environ 1,02 GiB. Les mesures mémoire sont indicatives : les architectures et les périmètres mesurés ne sont pas identiques.

## 3. Analyse qualitative

### Developer experience

KFP propose une interface orientée machine learning, avec visualisation du pipeline, des composants, des artefacts et de leur provenance. Le cache permet de réutiliser les résultats des étapes inchangées. Airflow propose une interface claire pour suivre les DAGs, les tâches et leurs journaux. Son DAG Python est simple à lire. Le transfert des fichiers entre tâches utilise un workspace partagé via le stockage objet ; XCom sert aux petites métadonnées.

### Scaling

KFP exécute les composants sous forme de pods Kubernetes et permet de définir des ressources, des délais et des retries par tâche. Airflow délègue également les tâches à Kubernetes via KubernetesPodOperator. Le parallélisme dépend de la configuration du cluster, des workers et des limites de concurrence. Aucun test de montée en charge n'a été réalisé.

### Debugging

Les deux interfaces permettent de consulter les journaux de chaque tâche. KFP facilite le suivi des entrées, sorties et artefacts. Airflow facilite le suivi des Task Instances et de leurs états. Aucun échec artificiel n'a été injecté pendant ce laboratoire.

## 4. Recommandation

Je choisirais KFP pour un projet centré sur le machine learning, nécessitant le suivi des expériences, des artefacts, du lineage et du cache des composants. Je choisirais Airflow pour orchestrer des workflows plus généraux, intégrer plusieurs systèmes et gérer des DAGs Python. Le choix dépend de l'écosystème existant, des compétences de l'équipe et des besoins de traçabilité.

## 5. Limites de la comparaison

Les temps d'installation, de premier lancement et de relance n'ont pas été chronométrés. Le hot-reload, les échecs artificiels et le parallélisme n'ont pas été testés. La mémoire de KFP n'a pas pu être isolée, car il fonctionne dans le cluster Kubernetes ; l'API Metrics Server n'était pas disponible. Les mesures ne constituent donc pas un benchmark équitable. Les résultats décrivent uniquement cette configuration de laboratoire et ne permettent pas de conclure sur les performances en production.
