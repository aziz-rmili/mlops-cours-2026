# Rapport de conformité — AI Act et RGPD — `scoring-model` v14

Binôme : aziz-rmili et safebouzidi199-art · Date : 26/12/2026 · Système : API `scoring-api`, InferenceService `scoring-model`, namespace `scoring`.

## 1. Classification du risque

- **Usage pédagogique** (le nôtre) : rien n'est mis sur le marché ni utilisé pour décider ; pas d'obligation propre au haut risque.
- **Usage réel visé** (décider de crédits à des personnes physiques) : **haut risque**, annexe III point 5 b du règlement (UE) 2024/1689 (évaluation de la solvabilité, hors détection de fraude).
- **Échéances** : interdictions (art. 5) depuis le 2/02/2025 ; modèles à usage général depuis le 2/08/2025 ; obligations haut risque de l'annexe III **reportées au 2/12/2027** par le règlement (UE) 2026/1744 (publié le 24/07/2026).
- **Déjà applicable** : RGPD, dont l'art. 22 (décision exclusivement automatisée) ; la CJUE (C-634/21, SCHUFA, 7/12/2023) juge qu'un score déterminant peut constituer une telle décision.

## 2. Checklist AI Act

| Obligation (système à haut risque) | Comment le projet y répond | Preuve |
|---|---|---|
| Gestion des risques (art. 9) | partiel : risques d'équité, de sécurité et de dérive mesurés ; pas de processus formalisé | rapports d'équité, alertes du Lab 7 |
| Données et gouvernance des données (art. 10) | partiel : données versionnées et validées ; données de 1973-1975, non représentatives | DVC, contrat Great Expectations |
| Documentation technique (art. 11) | partiel : Model Card et rapports versionnés | `model-card/model-card.md` |
| Journalisation (art. 12) | partiel : prédictions journalisées dans Loki, sans conservation durable | `monitoring/`, Lab 7 |
| Transparence (art. 13) | partiel : explications globales et locales, usages interdits documentés ; pas de notice utilisateur | `reports/explanations_local.md` |
| Contrôle humain (art. 14) | non : aucune revue humaine des refus n'est en place | — |
| Exactitude, robustesse, cybersécurité (art. 15) | partiel : métriques, gate de promotion, canary, image durcie, scans, RBAC ; CVE restantes | `reports/m7/`, `reports/trivy_*.txt` |

## 3. Preuves produites

- `reports/trivy_full.txt`, `trivy_critical.txt`, `trivy_distroless.txt` : vulnérabilités avant et après durcissement.
- `reports/modelscan_*.txt|json` : le pickle piégé est détecté.
- `reports/fairness_baseline.*`, `fairness_mitigated.*` : disparités et atténuations chiffrées.
- `reports/shap_*.png|json`, `explanations_local.md` : explications des décisions.
- `model-card/model-card.md` : usage, limites, métriques.
- `k8s/rbac-scoring.yaml`, `k8s/mlflow-creds-source.yaml` : moindre privilège et gestion des secrets.

## 4. Écarts identifiés

- Règle des 4/5 non respectée pour `age` (0,69), `personal_status` (0,60) et `foreign_worker` (0,62).
- Un cas limite change de décision avec un seul attribut sensible.
- Groupes trop petits pour conclure ; données anciennes.
- Non démontrables automatiquement : contrôle humain effectif, comité d'éthique, conservation de la documentation 10 ans, analyse d'impact.
- L'image durcie n'est pas encore celle de la production.

## 5. Recommandations

Avant tout usage réel : AIPD (RGPD art. 35) ; analyse d'impact sur les droits fondamentaux (AI Act art. 27) ; enregistrement dans la base de l'UE ; revue humaine et recours pour chaque refus ; données récentes ; atténuation des biais validée ; audit annuel.

## Sources

- AI Act, règlement (UE) 2024/1689 : https://eur-lex.europa.eu/eli/reg/2024/1689/oj
- RGPD, règlement (UE) 2016/679 : https://eur-lex.europa.eu/eli/reg/2016/679/oj
- Directive (UE) 2023/2225 sur le crédit aux consommateurs (applicable à partir du 20/11/2026) : https://eur-lex.europa.eu/eli/dir/2023/2225/oj
- CJUE, C-634/21, SCHUFA : https://curia.europa.eu/juris/liste.jsf?num=C-634/21
- Digital Omnibus sur l'IA, synthèse : https://www.orrick.com/en/Insights/2026/07/EU-AI-Act-Update-Digital-Omnibus-Finalizes-8-Compliance-Changes
