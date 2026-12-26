# Rapport — Lab 5 : serving avec KServe

Binôme : TODO · Dataset : german-credit · Modèle : `scoring-model` v11 ·
Seuil de décision servi : 0.3182

## 1. Résumé

L'InferenceService `scoring-model` est déployé avec KServe en mode Knative, derrière la passerelle Kourier. L'API utilise FastAPI et ONNX Runtime, avec autoscaling et un déploiement Canary. La version 2.0.0 du service, utilisant le modèle 11, a été promue à 100 % du trafic.

## 2. Benchmark de latence

Résultats des tests Locust sur `/predict`.

| Run | Requêtes | RPS | P50 (ms) | P95 (ms) | P99 (ms) | Erreurs (%) |
|---|---:|---:|---:|---:|---:|---:|
| run_100 | 33025 | 282.0 | 94 | 380 | 610 | 0.00 |
| run_500 | 57001 | 317.6 | 990 | 2100 | 3300 | 0.11 |
| run_1000 | Non exécuté | — | — | — | — | — |

Point de saturation : à 500 utilisateurs, le P99 atteint 3300 ms et le débit plafonne autour de 317.6 RPS. La charge a provoqué une forte utilisation du CPU et quelques erreurs HTTP 502. Le test à 1000 utilisateurs n'a pas été exécuté afin d'éviter une saturation supplémentaire de la machine.

## 3. Scale-up observé

| Run | Pods (max observé) | CPU moyen par pod | Temps pour atteindre ce nombre de pods |
|---|---|---|---|
| run_100 | Non relevé | Non relevé | Non mesuré |
| run_500 | Non relevé | Non relevé | Non mesuré |
| run_1000 | Non exécuté | — | — |

Scale-to-zero : délai non mesuré · Démarrage à froid : non mesuré.

## 4. Analyse canary

- Répartition observée sur 200 requêtes : 173 × 1.0.0 / 27 × 2.0.0.
- Pourcentages observés : 86.5 % pour v1 et 13.5 % pour v2, proches du split attendu de 90/10. L'écart observé est normal sur un échantillon de 200 requêtes.
- Les adresses dédiées ont été vérifiées : `PREV` répond en 1.0.0 et `LATEST` en 2.0.0.
- Décision : promotion de la version 2.0.0 à 100 %, car les tests de routage et de cohérence ont réussi.

## 5. Points d'amélioration

- Ajuster la cible de l'autoscaler en fonction des résultats de charge.
- Étudier une métrique de scaling basée sur la concurrence.
- Optimiser les ressources CPU et mémoire et le nombre de workers par pod.
- Étudier le batching pour améliorer le débit.
- Effectuer les tests à 1000 utilisateurs sur une machine disposant de davantage de ressources.
- Mesurer précisément le scale-up, le scale-to-zero et le démarrage à froid.

