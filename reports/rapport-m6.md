# Rapport — Lab 6 : CI/CD/CT de bout en bout

Binôme : Aziz Rmili (`aziz-rmili`), `safebouzidi199-art` · Fork : `aziz-rmili/mlops-cours-2026` ·
Dataset : `german-credit` · Image en prod à la fin du lab : `2.1.11` · `@champion` : v14

## 1. Architecture

```text
développeur --push/PR--> GitHub ----> GitHub Actions --push image--> GHCR
                           ^               |
                           |               +--commit du tag (staging)--> Git (k8s/overlays)
                           |                                                  ^      |
                           +------- commit modèle / canary / promotion ---+   |      | tiré par
                                                                          |   |      v
lot récent --> Evidently --POST + jeton--> webhook CT --lance--> KFP      |   |   Argo CD
                   |                          |                  |        |   |      | applique
                   v                          +------------------|--------+---+      v
                 MLflow <---- données, modèle, alias ------------+           KServe staging / prod
                                                                              (tire l'image de GHCR)
```

| Flèche | Qui pousse / qui tire |
|---|---|
| Code, PR | le développeur pousse vers GitHub |
| Image | GitHub Actions pousse vers GHCR ; KServe la tire |
| Tag de staging | GitHub Actions pousse un commit dans Git |
| Modèle, canary, promotion | le webhook (`pipelines/gitops.py`) pousse des commits avec les droits du développeur |
| Manifests | Argo CD tire Git et applique au cluster |
| Dérive | `trigger_ct detect` pousse l'événement au webhook (jeton `Bearer`) |
| Ré-entraînement | le webhook pousse un run à KFP ; les pods tirent les données de MLflow |

## 2. Temps du cycle

Démo de l'étape 9 du 26/12/2026 (run KFP `01ed8e75`, heure de Tunis). Sources : MLflow
(`scoring-drift`), API KFP, `git log --format='%cI %s'`.

| Étape | Début | Fin | Durée |
|---|---|---|---|
| Dérive détectée → run KFP lancé | 18:08:41 | 18:08:46 | 5 s |
| Pipeline CT (ingest → gate) | 18:08:46 | 18:14:23 | 5 min 37 |
| Commit du modèle → image publiée et tag de staging (CI) | 18:14:46 | 18:17:20 | 2 min 34 |
| Tag de staging → staging servi, canary commité | 18:17:20 | 18:18:10 | 50 s |
| Canary 10 % → promotion 100 % | 18:18:10 | 18:19:59 | 1 min 49 |
| **Cycle complet** | 18:08:41 | 18:19:59 | **11 min 18** |

L'étape dominante est le pipeline KFP (environ la moitié du cycle). Chaque composant démarre
son propre pod ; on pourrait le raccourcir avec une image de pipeline plus légère et déjà
présente sur les nœuds, et en regroupant les petites étapes.

## 3. Gates et décisions

Gate de promotion (`promotion-gate`), version 14 **promue** :

| Règle | Résultat |
|---|---|
| roc_auc >= 0.7 | OK |
| coût métier <= 108 (champion v13) | OK |

| Modèle | roc_auc | coût métier |
|---|---|---|
| challenger v14 | 0.8094 | 108 |
| champion v13 | 0.8094 | 108 |

La gate accepte un challenger à coût égal (tolérance 0).

Canary : 10 %, analyse naïve du webhook (50 prédictions sur la nouvelle révision, aucune
erreur tolérée), puis promotion à 100 %. Lors de l'étape 8, faite à la main avec `2.1.9` :
200 requêtes, 180 servies par `2.0.0` et 20 par `2.1.9`, puis 200 sur 200 après promotion.

### Écart avec l'énoncé et incidents

- L'énoncé demande `simulate --factor 2`. Notre contrat de données (Great Expectations) le
  rejette : `duration` atteint 144 et `age` 150, au-delà des bornes. Le run a échoué à
  `validate-data`, ce qui est le rôle de la gate. Nous n'avons pas modifié le contrat : la
  démo utilise `--factor 1.6`.
- L'export du modèle restait bloqué sur le téléchargement en plusieurs morceaux depuis
  MLflow. Contournement local dans `.env` : `MLFLOW_ENABLE_PROXY_MULTIPART_DOWNLOAD=false`.
- Sur ce poste (10 Go pour WSL), la mémoire d'échange s'est remplie et WSL a figé
  temporairement.

## 4. Points d'attention

- **Webhook** : jeton `Bearer` comparé avec `secrets.compare_digest`, écoute sur `127.0.0.1`
  seulement, un seul run à la fois et un délai de 600 s entre deux runs.
- **Gate humaine** : le CT est entièrement automatique. Le bot écrit sur `main` sans
  relecture ; en production, il faudrait une PR approuvée.
- **Retour arrière** : trafic (`gitops canary 0`), `@champion` (`gitops rollback` restaure
  `previous_champion`), Git (chaque mise en production est un commit).
- **Secrets** : `CT_WEBHOOK_TOKEN` dans `.env` (non versionné) ; la CI utilise
  `GITHUB_TOKEN` ; le bot pousse avec la clé SSH du développeur, ce qui lui donne trop de
  droits.

## 5. Différences avec la prod

- Gestionnaire de secrets au lieu de `.env`.
- Bot déployé dans le cluster, avec une identité limitée au dépôt.
- PR plutôt que commit direct, branche `main` protégée.
- Clusters séparés pour staging et prod, plan de reprise.
- Analyse du canary sur les métriques (erreurs, latence, distribution des scores) : Lab 7.
- Données récentes réelles et réellement étiquetées, métriques métier suivies dans le temps.

## 6. Captures d'écran

Run CT réussi dans KFP (7 étapes) :

![Run CT](m6/kfp-run-ct.jpg)

Onglet Actions :

![GitHub Actions](m6/github-actions.jpg)

Argo CD et InferenceServices (sorties texte, à la fin du cycle) :

```text
$ kubectl get applications.argoproj.io -n argocd
NAME              SYNC STATUS   HEALTH STATUS
scoring-prod      Synced        Healthy
scoring-staging   Synced        Healthy

$ kubectl get isvc -n scoring          # pendant le canary
NAME            READY   PREV   LATEST
scoring-model   True    90     10
```
