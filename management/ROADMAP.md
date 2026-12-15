# Roadmap — v0.2

Date : 2026-12-15. Nouvelle orientation : aide à l'investissement en colocation meublée, valorisation et négociation.
Référence : [PRD](../docs/PRD.md) et [Backlog](BACKLOG.md).

Proposition de planification : 24 sprints de capacité maximale 20 h (480 h, soit 60 JH sur convention de 8 h/JH). 4 h/jour, lundi–vendredi. 16 h de lots + 4 h de tests, documentation, revue et aléas par sprint. La v0.1 prévoyait 18 sprints/360 h ; les 6 sprints additionnels couvrent notamment valorisation, loyers, mobilité, simulation, négociation et aménagement. Dates et charges à affiner avec Ted et Dot, notamment selon accès aux sources et résultats des revues. Les sprints avancés sont des incréments ou PoC limités, non une promesse de production exhaustive.

## Jalons
| Jalon | Sprints | Charge cumulée | Valeur livrée |
|---|---|---:|---|
| M1 — MVP catalogue | S01–S06 | 120 h | Recherche dans le 94, collecte idempotente et catalogue |
| M2 — Produit investissement | S07–S12 | 240 h | Estimation, loyers, mobilité, cash-flow et négociation |
| M3 — Plateforme Data & IA | S13–S20 | 400 h | Lakehouse, événements, RAG, graphe, MCP et agent |
| M4 — Livraison industrialisée | S21–S24 | 480 h | Cloud, sécurité, FinOps, DAT et soutenance |

## Sprints
| Sprint | Incrément / technologies indicatives | Preuve principale |
|---|---|---|
| S01 | Cadrage, exigences, HLD, chiffrage | Revue architecture et risques sources |
| S02 | Socle Docker/Compose, GitHub Actions | Démarrage reproductible et CI |
| S03 | Qualification des sources et collecte Python par commune | Catalogue des sources, couverture et rejeu sans doublons |
| S04 | Airflow, MinIO, PostgreSQL | DAG quotidien, reprise après incident |
| S05 | dbt et modélisation | Mart métier testé, historique |
| S06 | FastAPI, Next.js/React | Catalogue fonctionnel et tri |
| S07 | DVF, SQL et BI | Données ventes qualifiées, dashboard |
| S08 | Comparables géographiques (PostGIS à étudier), estimation statistique | Fourchette, confiance et test historique |
| S09 | Observatoire des loyers en colocation, Python/dbt | Loyers sourcés, échantillons et repli manuel |
| S10 | INSEE, IDFM, OSM, géographie | Trajets et attractivité explicables |
| S11 | Simulateur Python/FastAPI/React | Cash-flow et scénarios vérifiés |
| S12 | Négociation et prix cible | Fiche comparative et impact financier |
| S13 | Spark, Iceberg, Dremio | PoC Lakehouse mesuré |
| S14 | Kafka et streaming | Événements et alertes idempotentes |
| S15 | Snowflake ou BigQuery | Entrepôt principal et benchmark d'alternative |
| S16 | LangChain, RAG, pgvector | Réponses réglementaires sourcées et évaluées |
| S17 | Analyse multimodale du potentiel d'aménagement | Scénarios prudents, preuves et inconnues |
| S18 | Neo4j, Cypher | Graphe minimal et relations vérifiées |
| S19 | MCP et Playwright | Outils contrôlés, parcours E2E |
| S20 | LangGraph | Agent avec état, reprise, dossier sourcé, validation humaine |
| S21 | Terraform, réseau, Kubernetes/Helm | Déploiement démonstrateur sur cloud choisi ou cluster local |
| S22 | CI/CD, GitOps, observabilité | Pipeline, traces et rollback |
| S23 | Sécurité, FinOps, charge, reprise | Rapport chiffré, restauration et évaluation IA |
| S24 | Qualification et soutenance | DAT final, démonstration et défense des choix |

## Règles d'arbitrage
- Le catalogue reste présentable après S06 ; une étude d'investissement démontrable après S12. Ne pas attendre S24 pour prospecter.
- Accès commercial et loyers par chambre sont les deux risques de faisabilité majeurs. En cas de blocage, utiliser fixtures signalées ou saisie manuelle autorisée ; pas de contournement ni de données fabriquées présentées comme réelles.
- HLD, LLD, ADR, sécurité, tests, sizing et FinOps progressent tout au long des sprints.
- Une seule implémentation principale par besoin ; alternatives comparées via benchmarks proportionnés. Azure, cloud supplémentaire, Copilot Studio/Power Automate, Qdrant avancé, MLOps : extensions conditionnelles non comprises.
- Les jalons et estimations sont révisables après démonstration et arbitrage ; aucun ticket n'est terminé sans preuve. Ted reste responsable de toute conception et implémentation.
