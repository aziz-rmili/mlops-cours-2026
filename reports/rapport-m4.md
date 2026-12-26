# Rapport — Lab 4 : packaging du modèle

Binôme : Med Aziz Rmili · Safe Bouzidi · Dataset : german-credit (`name` de dataset.yaml) · Modèle : `scoring-model` v11

## 1. Comparatif des tailles

| Image | Taille | CVE HIGH + CRITICAL |
|---|---|---|
| `scoring-api:naive` | 2.21 GB | 423 (416 HIGH, 7 CRITICAL) |
| `scoring-api:optimized` | 536 MB | 53 (53 HIGH, 0 CRITICAL) |
| `scoring-api:bentoml` | 1.41 GB | 178 (174 HIGH, 4 CRITICAL) |

L'image optimisée est la plus petite et présente le nombre de vulnérabilités le plus faible. Elle dépasse toutefois légèrement l'objectif de 500 MB.

## 2. Comparatif des latences

Benchmark réalisé sur une machine x86_64 avec Python 3.12.16 : 1000 appels par backend, après 10 appels de chauffe.

| Backend | P50 (ms) | P95 (ms) | P99 (ms) |
|---|---|---|---|
| sklearn_pipeline | 7.855 | 12.432 | 17.726 |
| onnx_python | 0.137 | 0.298 | 0.393 |
| onnx_batch_100 | 0.467 | 0.845 | 1.136 |

ONNX en prédiction individuelle est environ 57.5 fois plus rapide que scikit-learn en P50.

## 3. Interprétation

- **Pourquoi l'image optimisée est-elle plus petite ?** Elle utilise une image de base `python:3.12-slim` et une construction multi-stage. Elle installe uniquement les dépendances nécessaires à l'exécution et copie seulement les fichiers utiles au service et au modèle. Le contexte de build exclut notamment `.venv`, `.git`, `data` et `.env`.
- **Pourquoi ONNX est-il plus rapide que scikit-learn ?** Le modèle est exporté sous forme de graphe ONNX et exécuté avec ONNX Runtime. Cela réduit les surcoûts de la pipeline Python et permet une exécution optimisée. Le benchmark mesure une accélération de 57.5x en P50 pour une prédiction individuelle.
- **Que montrent les scans Trivy et ModelScan ?** Trivy trouve 53 vulnérabilités HIGH et aucune CRITICAL dans l'image optimisée, contre 423 vulnérabilités dont 7 CRITICAL pour l'image naïve et 178 dont 4 CRITICAL pour BentoML. ModelScan détecte un appel système dangereux dans le pickle malveillant. Le fichier ONNX est ignoré par ModelScan : cela ne constitue donc pas une preuve de sécurité. Le scan du modèle skops présente des erreurs de compatibilité avec NumPy et n'est pas concluant. `numpy.dtype` apparaît dans la liste des types non fiables de skops.

## 4. Choix recommandé

Je recommande l'image `scoring-api:optimized` pour la production dans ce cas d'usage. Elle est la plus légère des trois, fonctionne avec un utilisateur non-root, utilise ONNX Runtime et présente le nombre le plus faible de vulnérabilités détectées par Trivy, sans CVE CRITICAL.

Les 53 vulnérabilités HIGH restantes doivent néanmoins être analysées et corrigées avant un déploiement en production. La taille de 536 MB peut également être optimisée davantage.

## 5. Pistes d'amélioration

- **Quantification INT8 :** réduire la taille du modèle et potentiellement accélérer l'inférence, tout en vérifiant l'impact sur les performances prédictives.
- **Image distroless :** réduire davantage la surface d'attaque en supprimant les outils et composants inutiles à l'exécution.
- **Préchargement du modèle avec un Init Container :** télécharger le modèle avant le démarrage de l'application et le rendre disponible dans un volume partagé.
