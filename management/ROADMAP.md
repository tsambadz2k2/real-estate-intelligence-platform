# Roadmap — v0.3

Date : 2026-12-15. Nouvelle orientation : aide à l'investissement en colocation meublée, valorisation et négociation.
Référence : [PRD](../docs/PRD.md) et [Backlog](BACKLOG.md).

Proposition de planification : 24 sprints de capacité maximale 20 h (480 h, soit 60 JH sur convention de 8 h/JH). 4 h/jour, lundi–vendredi. 16 h de lots + 4 h de tests, documentation, revue et aléas par sprint. La v0.1 prévoyait 18 sprints/360 h ; les 6 sprints additionnels couvrent notamment valorisation, loyers, mobilité, simulation, négociation et aménagement. Dates et charges à affiner avec Ted et Dot, notamment selon accès aux sources et résultats des revues. Les sprints avancés sont des incréments ou PoC limités, non une promesse de production exhaustive.

## Jalons
| Jalon | Sprints | Charge cumulée | Valeur livrée |
|---|---|---:|---|
| M1 — MVP catalogue | S01–S06 | 120 h | Recherche dans le 94, double collecte idempotente et catalogue actif |
| M2 — Produit investissement | S07–S12 | 240 h | Estimation, loyers, mobilité, cash-flow et négociation |
| M3 — Plateforme Data & IA | S13–S20 | 400 h | Lakehouse, événements, RAG, graphe, MCP et agent |
| M4 — Livraison industrialisée | S21–S24 | 480 h | Cloud, sécurité, FinOps, DAT et soutenance |

## Sprints
| Sprint | Incrément / technologies indicatives | Preuve principale |
|---|---|---|
| S01 | Cadrage, exigences, HLD, chiffrage | Revue architecture et risques sources |
| S02 | Socle Docker/Compose, GitHub Actions | Démarrage reproductible et CI |
| S03 | Qualification Bien'ici et Full Load vente/location par commune | Catalogue des sources, couverture et rejeu sans doublons |
| S04 | Airflow, SeaweedFS, PostgreSQL, incrément/watermark, module média autorisé | DAGs quotidiens indépendants, reprise et PoC S3 |
| S05 | dbt-postgres, historique et réconciliation | Mart actif testé, retrait sans perte d'historique |
| S06 | FastAPI, Next.js/React | Catalogue, budget acquisition ±20 %, alertes, tri et galerie/placeholder |
| S07 | DVF, SQL et BI | Données ventes qualifiées, dashboard |
| S08 | Comparables géographiques (PostGIS à étudier), estimation statistique | Fourchette, confiance et test historique |
| S09 | Observatoire des loyers et charges de copropriété, géospatial 1 km | Médianes sourcées, effectifs, alertes et repli manuel |
| S10 | INSEE, IDFM, OSM, géographie | Trajets et attractivité explicables |
| S11 | Simulateur Python/FastAPI/React | Cash-flow et scénarios vérifiés |
| S12 | Négociation et prix cible | Fiche comparative et impact financier |
| S13 | SeaweedFS, Iceberg, Hive Metastore, Dremio Community, dbt-dremio ; Spark selon besoin | PoC Lakehouse et catalogue technique mesurés |
| S14 | Kafka et streaming | Événements et alertes idempotentes |
| S15 | OpenMetadata et étude Snowflake/BigQuery si capacité | Catalogue gouvernance, lineage dbt ; entrepôt cloud complet conditionnel |
| S16 | LangChain, RAG, pgvector | Réponses réglementaires sourcées et évaluées |
| S17 | Analyse multimodale du potentiel d'aménagement | Scénarios prudents, preuves et inconnues |
| S18 | Neo4j, Cypher | Graphe minimal et relations vérifiées |
| S19 | MCP et Playwright | Outils contrôlés, parcours E2E |
| S20 | LangGraph | Agent avec état, reprise, dossier sourcé, validation humaine |
| S21 | Terraform, réseau, Kubernetes/Helm | Déploiement démonstrateur OVHcloud ou cluster local ; exercice AWS temporaire conditionnel |
| S22 | CI/CD, GitOps, observabilité | Pipeline, traces et rollback |
| S23 | Sécurité, FinOps, charge, reprise | Rapport chiffré, restauration et évaluation IA |
| S24 | Qualification et soutenance | DAT final, démonstration et défense des choix |

## Règles d'arbitrage
- Le catalogue reste présentable après S06 ; une étude d'investissement démontrable après S12. Ne pas attendre S24 pour prospecter.
- Accès autorisé Bien'ici vente/location et champs de qualification des chambres sont des risques majeurs ; compatibilité SeaweedFS/Hive Metastore/Iceberg/Dremio Community et intégration OpenMetadata à prouver. En cas de blocage, utiliser fixtures signalées ou saisie manuelle autorisée ; pas de contournement ni de données fabriquées présentées comme réelles.
- HLD, LLD, ADR, sécurité, tests, sizing et FinOps progressent tout au long des sprints.
- Une seule implémentation principale par besoin ; alternatives comparées via benchmarks proportionnés. Azure, cloud supplémentaire, Copilot Studio/Power Automate, Qdrant avancé, MLOps, fiscalité LMNP et entrepôt cloud complet : extensions conditionnelles non comprises. Module média à découper et rechiffrer avant engagement en S04/S06. Enveloppe inchangée à titre prévisionnel ; re-chiffrer les lots étendus avant engagement, notamment S03–S05, S09, S13 et S15.
- Les jalons et estimations sont révisables après démonstration et arbitrage ; aucun ticket n'est terminé sans preuve. Ted reste responsable de toute conception et implémentation.
