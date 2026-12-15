# Product Backlog — v0.3

Date : 2026-12-15. Référence : [PRD](../docs/PRD.md) et [Roadmap](ROADMAP.md).
Statut : PROD-001 : cadrage approuvé, livrable à revoir ; ARCH-001 : brouillons en revue ; autres tickets non démarrés sauf preuve. Aucune clôture automatique. Les identifiants ci-dessous sont fonctionnels, pas des numéros GitHub. Capacité 20 h/sprint : 16 h de lots planifiés + 4 h de revue, tests, documentation et aléas. Les lots avancés sont à découper avant engagement.

| ID | Sprint | Résultat et critère d'acceptation principal | Dépendances | Priorité | Charge |
|---|---|---|---|---|---:|
| PROD-001 | S01 | PRODUCT_SCOPE : personas, parcours colocation, MVP, KPI, hypothèses et questions métier | — | P0 | 4 h |
| ARCH-001 | S01 | HLD MVP/cible et ADR stockage, catalogue technique, OLAP ; réseau, risques et critères PoC justifiés | PROD-001 | P0 | 6 h |
| ARCH-002 | S01 | NFR, volumes, sizing, coûts et chiffrage initial avec hypothèses | ARCH-001 | P0 | 4 h |
| MGMT-001 | S01 | Risques, accès aux sources, plan de qualification et stratégie de validation | PROD-001 | P0 | 2 h |
| INFRA-001 | S02 | Docker/Compose reproductible, réseau et CI minimale ; démarrage propre et tests | ARCH-001 | P0 | 16 h |
| DATA-QUAL-001 | S03 | Qualifier Bien'ici vente/location : droits, champs, dates, pagination, couverture, quotas ; fixtures si accès non autorisé | MGMT-001 | P0 | 4 h |
| DATA-001 | S03 | Deux collecteurs vente/location : full load exhaustif, brut idempotent, pagination ; couverture et rejeu | DATA-QUAL-001, INFRA-001 | P0 | 12 h |
| DATA-002 | S04 | Airflow, SeaweedFS, chargeur PostgreSQL ; 2 DAG indépendants, incrément watermark/48 h, manifestes, reprise ; PoC S3 ; sous-lot média conditionnel : téléchargement incrémental, hash, états et droits | DATA-001 | P0 | 16 h |
| DATA-003 | S05 | dbt-postgres : staging, règles vente/colocation, versions, réconciliation hebdo, statuts et mart actif ; tests échec/absence/republication | DATA-002 | P0 | 16 h |
| APP-001 | S06 | FastAPI/Next.js : budget acquisition et recherche ±20 %, alertes occupé/copropriété, tri stable, filtres, pagination, galerie/placeholder et photos autorisées via accès contrôlé ; démo | DATA-003 | P0 | 16 h |
| VAL-001 | S07 | Ingestion DVF et contrôles multi-lots, types et volumes ; provenance et fraîcheur | DATA-003 | P0 | 8 h |
| ANALYTICS-001 | S07 | Indicateurs marché par commune/période, dashboard initial et contrôles SQL | VAL-001 | P0 | 8 h |
| VAL-002 | S08 | Recherche comparables par localisation/surface/type/période ; repli explicite | VAL-001 | P0 | 8 h |
| VAL-003 | S08 | Estimation, fourchette et confiance ; validation historique et refus si données insuffisantes | VAL-002 | P0 | 8 h |
| RENT-001 | S09 | Qualification des chambres Bien'ici collectées dès S03 : champs explicites, texte, indices prix/surface/pièces, distinction HC/CC et ambiguïtés | DATA-QUAL-001 | P0 | 8 h |
| RENT-002 | S09 | Médiane loyers affichés par chambre et charges copropriété normalisées au m² dans rayon 1 km ; effectifs, fraîcheur, alertes, repli manuel | RENT-001, DATA-003 | P0 | 8 h |
| GEO-001 | S10 | Enrichissement INSEE, OSM, IDFM selon droits ; jointures et distances validées | DATA-QUAL-001, DATA-003 | P0 | 8 h |
| GEO-002 | S10 | Temps de trajet contextualisés et indicateur d'attractivité explicable, sans garantie d'occupation | GEO-001 | P0 | 8 h |
| FIN-001 | S11 | Calculs Python : financement, revenus, charges, vacance optionnelle sans défaut, rentabilités et cash-flow ; aucun seuil imposé ; tests limites | RENT-002 | P0 | 8 h |
| FIN-002 | S11 | Interface scénarios sans limites métier de chambres/travaux ; loyers, hypothèses et contraintes visibles | FIN-001, APP-001 | P0 | 8 h |
| VAL-004 | S12 | Analyse historique des baisses de prix et ancienneté observée ; provenance des arguments | DATA-003 | P0 | 4 h |
| VAL-005 | S12 | Prix d'achat maximal selon cash-flow cible ; tester objectifs impossibles et écart au marché | FIN-001, VAL-003 | P0 | 6 h |
| VAL-006 | S12 | Fiche de négociation : prix affiché, estimation, prix cible, offre indicative et impact ; aucune remise garantie | VAL-004, VAL-005, FIN-002 | P0 | 6 h |
| LAKE-001 | S13 | PoC SeaweedFS/Iceberg/Hive Metastore/Dremio Community/dbt-dremio ; Spark si justifié, benchmark, reprise et schéma | DATA-003 | P1 | 16 h |
| STREAM-001 | S14 | Kafka/streaming : événements rejouables, consommateurs idempotents, alertes et erreurs | DATA-003 | P1 | 16 h |
| DWH-001 | S15 | OpenMetadata : découverte, glossaire, lineage dbt et qualité ; intégration Dremio à qualifier ; étude Snowflake/BigQuery si capacité | DATA-003 | P1 | 16 h |
| AI-001 | S16 | LangChain/pgvector : corpus juridique daté, recherche sourcée, contrôle d'accès et évaluation ; Qdrant facultatif | INFRA-001, DATA-QUAL-001 | P1 | 16 h |
| LAYOUT-001 | S17 | Analyse à la demande des descriptions/plans/photos autorisés : chambres, surfaces, ouvertures, sanitaires ; distinguer confirmé/potentiel/inconnu, contrôle humain | APP-001, AI-001 | P1 | 16 h |
| GRAPH-001 | S18 | Neo4j : graphe minimal de biens, communes, transport, documents ; relations justifiées et requêtes testées | GEO-001, AI-001 | P1 | 16 h |
| AI-003 | S19 | MCP outils métier typés, lecture seule et permissions ; Playwright E2E sur parcours autorisés | VAL-006, GEO-002, AI-001, LAYOUT-001 | P1 | 16 h |
| AI-004 | S20 | LangGraph : orchestration, état, checkpoints, erreurs, validation humaine et dossier sourcé incluant négociation (VAL-007) ; évaluation | AI-003, GRAPH-001 | P1 | 16 h |
| CLOUD-001 | S21 | Terraform, VPC/réseau, Kubernetes/Helm, déploiement démonstrateur OVHcloud, exercice AWS temporaire si budget et secrets protégés ; preuve de déploiement/destruction | APP-001, AI-004 | P1 | 16 h |
| OPS-001 | S22 | CI/CD, GitOps, métriques/traces, alertes, rollback et runbooks testés | CLOUD-001 | P1 | 16 h |
| QUAL-001 | S23 | Sécurité, charge, reprise, coût réel et tests agent : rapport chiffré, risques résiduels | OPS-001 | P1 | 16 h |
| DELIVERY-001 | S24 | DAT/HLD/LLD/ADR finaux, dossier d'investissement, démonstration et soutenance client | QUAL-001 | P1 | 16 h |

Total planifié : 384 h de lots + 96 h de réserve = 480 h maximum de référence. Les charges sont estimatives ; le module négociation couvre des travaux déjà prévus, sans double comptage. P0 : catalogue et premier produit métier ; P1 : enrichissements, agent et industrialisation indispensables à la cible de démonstration ; P2 : options.

## Backlog d'extensions (non engagé)
- EXT-001 : Azure, deuxième cloud complet, second entrepôt Snowflake/BigQuery ; comparer coût et nécessité.
- EXT-002 : Copilot Studio et Power Automate selon licences et accès.
- EXT-003 : Qdrant, recherche hybride/reranking avancés, modèles d'estimation ML et MLflow avec benchmark.
- EXT-004 : données locatives supplémentaires, fiscalité LMNP, extension géographique, intégration Géorisques détaillée.
- EXT-005 : implémentation complète d'un entrepôt Snowflake ou BigQuery si l'étude S15 ne suffit pas ; chiffrage séparé.
Charges à estimer avant ajout ; aucun engagement implicite. Les lots DATA-001 à DATA-003, APP-001, RENT-002 et LAKE-001 sont élargis (dont module média conditionnel en DATA-002/APP-001) : confirmer les charges en revue, découper ou décaler plutôt que dépasser 20 h/sprint.

## Definition of Ready
Besoin et critères testables, dépendances et charge identifiées, accès et droits vérifiés ou alternative explicite ; plan de test et preuves attendues. Le PO et Ted confirment la capacité.

## Definition of Done
Critères satisfaits, preuves dans PR ou commit documentaire, tests pertinents passés, docs et ADR mis à jour, sécurité et qualité vérifiées, démonstration acceptée par le PO. Ted valide les décisions techniques et la fusion de son code ; Dot suit le statut réel. Un ticket documentaire ne nécessite pas de code artificiel. Aucun ticket déclaré terminé sans preuve.
