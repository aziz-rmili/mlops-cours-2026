# Model Card — `scoring-model` v14 (évaluation du risque de non-remboursement d'un crédit)

Binôme : aziz-rmili et safebouzidi199-art · Dataset : german-credit · Date : 26/12/2026 ·
Statut : prototype pédagogique, servi sur un cluster local ; aucune décision réelle.

> Format : Mitchell et al., *Model Cards for Model Reporting* (FAT* 2019), sections 1 à 9,
> complétées par la sécurité de la chaîne (10) et le cadre réglementaire (11).

## 1. Détails du modèle

- **Nom / version** : `scoring-model` v14, alias `@champion`, run MLflow `8df4b26342624d76aa725c4ba34a31e7`.
- **Type** : pipeline scikit-learn (prétraitement + régression logistique, `C=0.1`, `class_weight=balanced`, `random_state=42`).
- **Sortie et décision** : probabilité de la classe `bad` ; refus si P(bad) >= 0,3182, seuil qui minimise le coût métier (un mauvais payeur accepté coûte 5, un bon payeur refusé 1).
- **Artefacts** : skops dans le Registry ; export ONNX (`packaging/model/model.onnx`, opset 17) servi par l'API ; image Docker `scoring-api`.
- **Traçabilité** : DVC (données), MLflow (runs et versions), Git (code, image, déploiement GitOps). La v14 vient du pipeline de ré-entraînement continu (Lab 6) après une dérive simulée.
- **Contact / licence / citation** : binôme ci-dessus. Données : CC BY 4.0, Hofmann, H. (1994), *Statlog (German Credit Data)*, UCI, https://doi.org/10.24432/C5NC77.

## 2. Usage prévu

- **Usage primaire** : support pédagogique d'une chaîne MLOps (entraînement, service, surveillance, audit).
- **Utilisateurs visés** : étudiants et enseignants du cours.
- **Usages interdits (hors périmètre)** :
  1. refuser ou accorder automatiquement un crédit réel ;
  2. fixer un taux, un plafond ou un prix à partir du score ;
  3. l'appliquer à une autre population, un autre pays ou une autre époque ;
  4. cibler ou écarter un groupe à partir de l'âge, du statut personnel ou de la nationalité ;
  5. le réutiliser pour l'assurance, le logement ou l'emploi.

## 3. Facteurs

- **Attributs sensibles** : `age` (<25 / >=25), `personal_status` (mêle sexe et situation familiale), `foreign_worker`.
- **Utilisation directe** : oui, les trois sont des variables d'entrée. SHAP les classe `personal_status` 6e, `foreign_worker` 16e et `age` 17e sur 20.
- **Proxies** : sans la colonne, le groupe reste devinable (AUC 0,77 pour `age`, 0,71 pour `personal_status`, 0,78 pour `foreign_worker`), via notamment `housing`, `employment`, `duration`. Retirer la colonne ne suffit donc pas.
- **Environnement** : données de 1973-1975 en Deutsche Mark ; monnaie, marché du travail et droit ont changé.

## 4. Métriques

### Performance globale (200 demandes de test, seuil 0,3182)

| Modèle | ROC AUC | Rappel | Précision | F1 | Accuracy | Refus | Coût métier |
|---|---|---|---|---|---|---|---|
| Champion v14 | 0,801 | 0,867 | 0,448 | 0,591 | 0,640 | 58 % | 104 |
| Tout refuser | 0,5 | 1,000 | 0,300 | 0,462 | 0,300 | 100 % | 140 |
| Tout accepter | 0,5 | 0,000 | — | 0,000 | 0,700 | 0 % | 300 |

Confusion : 76 vrais négatifs, 64 faux positifs, 8 faux négatifs, 52 vrais positifs.
Le run MLflow de la v14 journalise des valeurs un peu différentes (ROC AUC 0,809, coût 108) : il a été évalué sur le jeu de test du pipeline de ré-entraînement, l'audit sur `data/processed/test.csv` du poste.

### Performance par groupe

#### age

| Groupe | n | Défaut réel | Refus [IC 95 %] | TPR | FPR | Coût/demande |
|---|---|---|---|---|---|---|
| <25 | 39 | 49% | 69% [55% ; 83%] | 89% | 50% | 0.51 |
| >=25 | 161 | 25% | 55% [46% ; 63%] | 85% | 45% | 0.52 |

#### personal_status

| Groupe | n | Défaut réel | Refus [IC 95 %] | TPR | FPR | Coût/demande |
|---|---|---|---|---|---|---|
| female div/dep/mar | 61 | 33% | 70% [57% ; 80%] | 95% | 59% | 0.48 |
| male div/sep | 9 | 33% | 67% [33% ; 100%] | 100% | 50% | 0.33 |
| male mar/wid | 12 | 25% | 58% [25% ; 88%] | 67% | 56% | 0.83 |
| male single | 118 | 29% | 51% [41% ; 59%] | 82% | 38% | 0.53 |

#### foreign_worker

| Groupe | n | Défaut réel | Refus [IC 95 %] | TPR | FPR | Coût/demande |
|---|---|---|---|---|---|---|
| no | 6 | 17% | 33% [0% ; 84%] | 100% | 20% | 0.17 |
| yes | 194 | 30% | 59% [50% ; 65%] | 86% | 47% | 0.53 |

### Indicateurs d'équité

| Attribut | Écart de parité (refus) | Ratio d'acceptation (4/5) | Écart equalized odds |
|---|---|---|---|
| age | 0,140 | 0,688 | 0,050 |
| personal_status | 0,196 | 0,600 | 0,333 |
| foreign_worker | 0,254 | 0,619 | 0,267 |

Les trois attributs sont **sous le seuil de 0,8** de la règle des 4/5.

## 5. Données d'évaluation

200 demandes (20 % des 1 000, tirage stratifié à graine fixe), dont 60 mauvais payeurs. Plusieurs groupes ont moins de 30 demandes (`male div/sep` 9, `male mar/wid` 12, `foreign_worker=no` 6) : leurs taux ne sont pas exploitables, comme le montrent les intervalles de confiance.

## 6. Données d'entraînement

German Credit (UCI), 1973-1975, licence CC BY 4.0, 800 demandes d'entraînement pour le modèle initial ; la v14 a été ré-entraînée avec des demandes ajoutées par la dérive simulée du Lab 6. Échantillon ancien, limité à une banque allemande, avec sur-représentation volontaire des mauvais payeurs (30 %). `personal_status` ne permet pas d'isoler le sexe.

## 7. Analyse quantitative

Les moins de 25 ans sont plus refusés (69 % contre 55 %), le groupe `female div/dep/mar` aussi (70 % contre 51 % pour `male single`), et les travailleurs étrangers (59 % contre 33 %, sur seulement 6 non-étrangers).

**Atténuations comparées** (`reports/fairness_mitigated.txt`) :

```text
Champion v14 · seuil 0.318 · coût de référence 104

=== Attribut sensible : age ===
                             coût    Δcoût refus DP diff ratio acc. EO diff attribut en prod
champion                      104    +0.0%   58%   0.140       0.69   0.050              oui
sans_attribut                 111    +6.7%   64%   0.154       0.60   0.094              non
threshold_optimizer_accuracy  248  +138.5%    7%   0.040       0.96   0.037              oui
threshold_optimizer_cout      120   +15.4%   60%   0.013       0.97   0.117              oui
exponentiated_gradient        116   +11.5%   64%   0.065       0.83   0.118              non
Proxy : le groupe se devine sans la colonne avec une AUC de 0.77
        variables les plus révélatrices : housing (0.69), personal_status (0.67), employment (0.63)

=== Attribut sensible : personal_status ===
                             coût   Δcoût refus DP diff ratio acc. EO diff attribut en prod
champion                      104   +0.0%   58%   0.196       0.60   0.333              oui
sans_attribut                 119  +14.4%   68%   0.172       0.49   0.389              non
threshold_optimizer_accuracy  164  +57.7%   25%   0.216       0.72   0.588              oui
threshold_optimizer_cout      100   -3.8%   65%   0.278       0.44   0.333              oui
exponentiated_gradient        118  +13.5%   65%   0.140       0.64   0.333              non
Proxy : le groupe se devine sans la colonne avec une AUC de 0.71
        variables les plus révélatrices : age (0.64), housing (0.61), employment (0.61)

=== Attribut sensible : foreign_worker ===
                             coût   Δcoût refus DP diff ratio acc. EO diff attribut en prod
champion                      104   +0.0%   58%   0.254       0.62   0.267              oui
sans_attribut                 107   +2.9%   62%   0.129       0.74   0.119              non
threshold_optimizer_accuracy  184  +76.9%   20%   0.034       0.96   0.576              oui
threshold_optimizer_cout      105   +1.0%   58%   0.088       0.82   0.136              oui
exponentiated_gradient        110   +5.8%   64%   0.144       0.71   0.141              non
Proxy : le groupe se devine sans la colonne avec une AUC de 0.78
        variables les plus révélatrices : duration (0.77), property_magnitude (0.67), purpose (0.67)

-> reports/fairness_mitigated.json
```

**Décision** : aucune atténuation déployée dans ce prototype. Aucune stratégie n'améliore les trois attributs à la fois sans surcoût ou effet de bord ; `ThresholdOptimizer` utilise l'attribut sensible au moment de décider, ce qui pose un problème juridique. Recommandation : ré-entraînement sous contrainte, validé sur davantage de données.

**SHAP** : variables les plus influentes `checking_status` (0,53), `savings_status` (0,28), `installment_commitment` (0,25), `credit_history` (0,25), `purpose` (0,23). Cas locaux (`reports/explanations_local.md`) : le cas limite (demande 807, P(bad)=0,317, accord) **bascule en refus** si l'on change seulement `age` en <25, `personal_status` en `female div/dep/mar` ou `male div/sep`, ou `foreign_worker` en `yes`.

## 8. Considérations éthiques

- **Discrimination directe** : le modèle utilise les attributs sensibles ; près du seuil, ils suffisent à changer la décision.
- **Discrimination indirecte** : des variables comme le logement ou l'emploi les reflètent.
- **Biais historiques** : les pratiques de crédit des années 1970 sont apprises telles quelles.
- **Coût social** : un bon payeur refusé à tort (FPR 46 % au global) perd l'accès au crédit ; ce préjudice n'apparaît que faiblement dans le coût métier.

## 9. Mises en garde et recommandations

Ne pas décider automatiquement avec ce modèle. Avant tout usage réel : données récentes et représentatives, suppression ou justification juridique des attributs sensibles, atténuation validée, revue humaine des refus et droit de contestation, analyses d'impact (AIPD et droits fondamentaux).

## 10. Sécurité de la chaîne

- **Image durcie** (`packaging/Dockerfile.distroless`, base DHI, sans shell, UID 65532) : CVE HIGH de 53 à 21 (20 paquets Debian, 1 paquet Python `setuptools`), 0 CRITICAL (`reports/trivy_*.txt`). L'image durcie est publiée sous `1.0.0-distroless` mais n'est pas celle servie en production.
- **ModelScan** : le pickle piégé est détecté (CRITICAL `posix.system`) ; l'ONNX n'est pas exécutable ; le skops du champion ne demande que `numpy.dtype`.
- **RBAC** : ServiceAccount `scoring-sa`, sans jeton monté, lecture d'un seul Secret (`k8s/rbac-scoring.yaml`).
- **Secrets** : External Secrets Operator synchronise `s3-credentials` (`k8s/mlflow-creds-source.yaml`).

## 11. Cadre réglementaire

Utilisé pour de vrais crédits, le système serait **à haut risque** (AI Act, annexe III, point 5 b), avec des obligations applicables au 2 décembre 2027 ; le RGPD (art. 22) s'applique déjà. Détail : `reports/compliance-ai-act.md`.
