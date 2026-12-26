# Rapport — Lab 7 : monitoring du modèle de scoring

Exécution du 26/12/2026. Les heures sont en UTC.

## 1. Architecture déployée

```text
demandes -> Kourier :30080 -> ISVC scoring-model (révisions Knative stable + canary)
                               |  GET /metrics                 |  journal JSON des prédictions
                               v                               v
                     PodMonitor -> Prometheus             Alloy -> Loki
                                     |      |                        |
                                Grafana   Alertmanager -> webhook    v
                                     ^                       CronJob scoring-drift (15 min, Evidently)
                                     +------- Pushgateway <----------+---> rapport HTML sur S3
                                                                     |
                        webhook de ré-entraînement (Lab 6, poste) <--+ (lancé à la main)
                                     |
                          pipeline KFP ct-pipeline -> Git -> Argo CD
```

## 2. Instrumentation et dashboard

| Métrique | Type | Labels | Question |
|---|---|---|---|
| `ml_predictions_total` | Counter | model, version, outcome | que décide le modèle ? |
| `ml_inference_latency_seconds` | Histogram | — | le SLO de latence est-il tenu ? |
| `ml_prediction_score` | Histogram | — | la distribution des scores change-t-elle ? |
| `ml_predictions_by_group_total` | Counter | attribute, group, outcome | les groupes sont-ils traités différemment ? |
| `http_requests_total` | Counter | method, handler, code | trafic et erreurs |
| `ml_model_info` | Info | model, model_version, api_version, threshold | quelle version répond ? |

Trafic normal (dashboard `scoring-overview`) :

![Dashboard en charge normale](m7/dashboard-charge-normale.jpg)

Rangée drift du dashboard, après retour au trafic normal :

![Rangée drift](m7/dashboard-drift-evidently.jpg)

Pendant le drift : sur ce poste, Grafana redémarrait sous la charge et la capture n'a pas pu
être faite. La courbe ci-dessous n'est **pas** une capture Grafana : elle est tracée à partir des
mêmes séries Prometheus.

![Période de drift (données Prometheus)](m7/drift-prometheus.png)

## 3. Alertes

| Alerte | Condition (résumé, voir `monitoring/scoring-alerts.yaml`) | Sévérité | Runbook |
|---|---|---|---|
| ScoringHighLatency | P95 sur 5 min > 200 ms pendant 5 min | warning | `monitoring/runbooks.md` |
| ScoringErrorBudgetBurn | taux d'erreur à 14,4 ou 6 fois le budget du SLO 99,5 % | critical | idem |
| ScoringDataDrift | `ml_drift_detected == 1` pendant 5 min | warning | idem |
| ScoringPositiveRateShift | taux de refus à plus de 10 points de la moyenne sur 6 h | warning | idem |
| ScoringNoReplicaAvailable | aucun pod disponible pendant 2 min | critical | idem |
| ScoringDriftJobStale | rien publié par le job de drift depuis 45 min | warning | idem |

Le routage (`AlertmanagerConfig`) envoie vers un webhook de test webhook.site ; son URL est
dans le Secret `slack-webhook`, pas dans Git.

**Pourquoi un burn rate ?** Un seuil brut sur le taux d'erreur réagit à un pic sans conséquence
ou rate une dégradation lente. Le burn rate mesure à quelle vitesse le budget d'erreur du SLO est
consommé, sur plusieurs fenêtres : on n'alerte que si le SLO est réellement menacé.

## 4. Démo drift → alerte → ré-entraînement

| Heure (UTC) | Événement |
|---|---|
| 19:42 | run de référence du job : 3 534 demandes, 0/20 variables en dérive |
| 19:44 | alerte de test reçue sur le webhook |
| ~19:51 | début du trafic dérivé (`age` × 0,6, `credit_amount` × 2,5), 20 min, 20 906 demandes, 0 erreur |
| 19:58 | job de drift : `age` PSI 4,162 et `credit_amount` PSI 1,413 (2/20, part 0,10) |
| 19:59 | webhook CT : HTTP 202, run KFP `3cc9f649-bc94-4718-a9ae-0e433a931cb2` |
| 20:04 | alerte `ScoringDataDrift` Firing, notification reçue |

Le taux de refus est passé d'environ 58 % à 65 %. Le lab annonce 78-80 % : l'écart vient sans
doute du modèle ré-entraîné au Lab 6 (v14), qui n'est pas celui du lab.

Le run KFP a réussi mais la gate n'a pas promu de nouveau `@champion` : les étiquettes de
référence n'ont pas changé, le modèle en production reste la v14.

## 5. Analyse du canary

Sans nouveau modèle, et la prod servant déjà l'image de staging, redéployer la même référence
n'aurait créé aucune révision. L'image `scoring-api:2.1.13` a donc été recopiée dans le registry
local et déployée avec `gitops deploy --image` : même modèle et même seuil des deux côtés.

| Étape | Commit | Résultat |
|---|---|---|
| canary 10 % | `b159c02` | 6 garde-fous PASS → CONTINUE |
| canary 50 % | `aad2add` | 6 garde-fous PASS → PROMOTE |
| promotion 100 % | `e7aa9b9` | voir `m7/canary-analysis-promotion.md` |
| canary défectueux 10 % (image 2.0.0 sans métriques) | `1211f07` | observabilité FAIL (up=0) → ROLLBACK |
| retour arrière | `f373ac1` | code retour 1, alias du modèle inchangé |
| redéploiement de l'image GHCR 2.1.13 à 100 % | `97fcba7` | état final |

État final : révision `scoring-model-predictor-00010`, 100 %, image GHCR `2.1.13`, modèle v14.
La dernière analyse (le ROLLBACK) est dans `m7/canary-analysis.md`.

## 6. Améliorations à prévoir

1. Appeler le ré-entraînement directement depuis Alertmanager (service dans le cluster), pour
   qu'une alerte mise en silence suspende aussi le ré-entraînement.
2. Joindre les labels réels retardés pour mesurer la performance, pas seulement la dérive.
3. Conserver Prometheus et Loki sur des volumes persistants, avec une rétention définie.
4. Donner plus de mémoire au cluster : avec la stack complète, Grafana et plusieurs composants
   redémarraient ; KFP a été mis en pause pour finir le lab.
