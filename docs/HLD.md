# High Level Design — Real Estate Intelligence Platform
Version 0.3, 2026-12-15. ARCH-001. Architecte : Ted. Brouillon de référence approuvé dans son orientation ; revue technique, réseau et PoC en attente.
Références : [PRD v0.3](PRD.md), [Product Scope](PRODUCT_SCOPE.md), [ADR-001](adr/ADR-001-OBJECT-STORAGE.md), [ADR-002](adr/ADR-002-ICEBERG-CATALOG.md), [ADR-003](adr/ADR-003-QUERY-ENGINE.md).

## 1. Contexte et périmètre
Plateforme locale puis Cloud d'aide à la décision pour la colocation meublée dans le 94. MVP S01–S06 : double ingestion Bien'ici, catalogue actif, historique, règles SQL. M2 : DVF, charges et loyers à 1 km, mobilité, simulation, négociation. M3 : Lakehouse, gouvernance, streaming et agents. M4 : exploitation industrialisée. Les accès commerciaux ne sont pas acquis ; fixtures signalées en attendant.

## 2. Exigences non fonctionnelles
20 utilisateurs simultanés, 5 000 annonces MVP et 50 000 cible (hypothèses cumulées à mesurer), p95 catalogue <=500 ms, disponibilité 99 % mensuelle, RPO 24 h, RTO 4 h après prise en charge, Cloud <=100 EUR/mois. Collectes à minuit Europe/Paris, recouvrement 48 h et réconciliation hebdomadaire. Objectifs à tester, pas de SLA garanti ni astreinte.

## 3. Vue MVP — Docker Compose
```mermaid
flowchart TD
  SRC["Bien'ici vente/location autorisées ou fixtures"] --> C["Collecteurs Python indépendants"]
  A["Airflow"] -. orchestre .-> C
  C -->|S3 Boto3| S["SeaweedFS Bronze"]
  S -->|S3| L["Chargeur Python"]
  L -->|SQL| P[("PostgreSQL staging/Silver/Gold")]
  DBT["dbt-postgres"] <-->|SQL| P
  A -. orchestre .-> L
  A -. orchestre .-> DBT
  A -. orchestre .-> R["Réconciliation hebdomadaire"]
  R --> P
  P <-->|SQL| API["FastAPI"]
  API <-->|REST HTTPS| UI["Next.js React"]
```
dbt-postgres envoie du SQL à PostgreSQL et ne lit pas directement SeaweedFS ; le chargeur explicite assure ce transfert. Silver et Gold sont logiques dans PostgreSQL au MVP. Aucune dépendance initiale à Spark, Iceberg, Dremio, Hive Metastore, OpenMetadata ou aux LLM. Le module média, lorsque les droits le permettent, complète ce flux (section 4 bis).

## 4. Flux et cycle de vie
Full load initial exhaustif autorisé, par commune et flux ; pas de plafond arbitraire. Ensuite incréments sur fenêtre dernier watermark validé moins 48 h à borne haute figée, récent d'abord, pagination complète. Watermark distinct par flux/périmètre, avance après validation ; reprise sans doublon ; si dates de modification indisponibles, comparer snapshots autorisés. Manifestes (run, pages, bornes, volumes, état, références brutes). Échecs indépendants ; conserver dernière publication valide et afficher fraîcheur. Réconciliation hebdomadaire uniquement sur inventaire complet ou vérification autorisée. ACTIVE visible ; INACTIVE archivée et masquée, UNKNOWN incertaine ; SOLD/RENTED sur preuve seulement. Réactivation possible. Conservation selon droits et politique de rétention.

## 4 bis. Media Management — photos et plans
```mermaid
flowchart LR
  B["Bien'ici : métadonnées / références autorisées"] --> Q["Manifestes / file logique média"]
  Q --> M["Worker Python orchestré par Airflow"]
  M -->|S3| S["SeaweedFS : originaux et miniatures"]
  M -->|SQL| P[("PostgreSQL : références et états")]
  P --> F["FastAPI : droits et accès média"]
  S --> F
  F --> U["Next.js : galerie"]
  F --> V["Service multimodal à la demande (M3)"]
```
- Les collectes vente/location restent indépendantes du téléchargement des binaires. Jobs médias bornés, reprise et erreurs isolées ; le catalogue fonctionne même si une image échoue. Ne pas télécharger à nouveau tous les médias à chaque batch.
- Vérifier les droits de téléchargement, conservation, affichage, transformation et analyse IA, ainsi que l'envoi à un fournisseur LLM. Sans droits établis : fixtures ou documents fournis autorisés ; lien source si permis, aucun hotlink présumé autorisé.
- Détecter médias nouveaux/modifiés via identifiant/version ou métadonnées fiables ; hash SHA-256 sur contenu téléchargé pour déduplication exacte et intégrité. URLs temporaires non utilisées comme identifiants stables. Associer annonce/version et média, ordre, type, taille, hash, date, provenance, droits, état et clé S3. Gérer les liens multiples et les suppressions sans perdre les références encore légitimes.
- Objets privés SeaweedFS (originaux et miniatures WebP si autorisées) ; accès contrôlé par API ou URL signée courte à qualifier, pas de bucket public par défaut. Validation format/taille, limites de téléchargement, protection SSRF, traitement isolé des fichiers, données sensibles et purge selon droits. Rejouabilité, états manquant/en attente/disponible/erreur, placeholder frontend.
- Analyse multimodale à la demande, pas de vision systématique au batch. Déduire uniquement des indices visuels (pièces, ouvertures visibles, état apparent), ne pas certifier surfaces, structure, conformité ou faisabilité de travaux. Validation humaine.
- Hypothèse 15 images de 500 kB par annonce : 37,5 GB au MVP, 375 GB à la cible pour le jeu courant, hors versions et miniatures. Mesurer nombre, tailles, taux de nouveauté, déduplication, trafic, stockage et rétention avant extension. Voir [SIZING](SIZING.md) et [FINOPS](FINOPS.md).

## 5. Données conceptuelles et règles
Commune (INSEE, géométrie), Listing (source/id/type/statut/coordonnées), ListingVersion, IngestionRun, TransactionDVF, RentalComparable, MarketIndicator, InvestmentScenario, Document, AgentRun. Clés, SCD2 ou équivalent et transitions à détailler au LLD.
Critères vente : ancien, >=75 m², DPE A–D ; budget acquisition 130–180 kEUR avec frais distincts des travaux, recherche ±20 % autour du prix cible ; signaler vendu occupé et copropriété en difficulté. Classification colocation par champs explicites et description, prix/surface/pièces comme indices ; HC/CC et logements entiers distincts, cas ambigus exclus des médianes. Médianes des loyers affichés par chambre et charges mensuelles au m² dans rayon maximal 1 km (charges surface ±20 %, prestations comparables). Effectif, période, incertitude ; pas de rayon élargi automatiquement. PostGIS pour géospatial à qualifier. DVF distinct des prix affichés ; calculs financiers Python déterministes, contraintes légales et validation humaine.

## 6. Architecture cible — Lakehouse, gouvernance et agents
```mermaid
flowchart LR
  SRC["Sources autorisées / Open Data"] --> ING["Python + Airflow"]
  ING -->|S3| OBJ["SeaweedFS : Bronze, documents, artefacts"]
  SP["Spark si justifié"] <-->|S3| OBJ
  SP <-->|Thrift| HMS["Hive Metastore"]
  HMS --> META[("Base métadonnées Hive")]
  SP --> ICE["Iceberg : Silver/Gold sur SeaweedFS"]
  D["Dremio Community"] <-->|Thrift / catalogue| HMS
  D <-->|S3| ICE
  DBT["dbt-dremio"] <-->|API SQL| D
  D --> PUB["Publication Python / Airflow"]
  PUB --> PG[("PostgreSQL / PostGIS")]
  PUB --> K["Kafka : événements internes"]
  K --> CONS["Consommateurs / alertes"]
  PG <--> API["FastAPI"]
  API <--> UI["Next.js"]
  OBJ --> DOC["Extraction / LangChain / embeddings"]
  DOC --> VEC[("pgvector")]
  DOC --> KG[("Neo4j")]
  VEC --> API
  KG --> API
  UI <--> AG["LangGraph"]
  AG <--> MCP["MCP : outils autorisés"]
  MCP <--> API
  AG <--> STATE[("PostgreSQL : checkpoints")]
  AG <--> LLM["LLM"]
  AG --> ART["Service artefacts"]
  ART --> OBJ
  OM["OpenMetadata : gouvernance"] -. métadonnées .-> D
  OM -. artefacts dbt .-> DBT
  OM -. métadonnées .-> PG
```
Les flèches représentent des interfaces logiques, pas un déploiement validé. Hive Metastore enregistre namespaces/tables et pointeurs de métadonnées ; les métadonnées Iceberg et fichiers restent sur stockage objet. OpenMetadata est indépendant, dédié à la découverte, descriptions, qualité et lineage ; connecteurs et versions à qualifier. Dremio Community conservé, pas de dépendance au REST Catalog générique payant ; vérifier lecture/écriture et matérialisations Iceberg avec Hive selon version. Spark peut matérialiser si le moteur ne le permet pas, via contrat et ADR ; pas deux moteurs de transformation concurrents par défaut. Trino non retenu, alternative uniquement sur nouvel arbitrage.

| Interface | Protocole / responsabilité |
|---|---|
| Sources → collecteurs | HTTPS, accès autorisé |
| Collecteurs/chargeur/Spark/Dremio → SeaweedFS | S3 compatible, endpoints et authentification à tester |
| Spark/Dremio → Hive Metastore | Thrift, versions et opérations à valider |
| Hive → base métadonnées | SQL, stockage durable et sauvegarde |
| dbt → PostgreSQL / Dremio | Adaptateurs dbt-postgres (MVP), dbt-dremio (cible) |
| Publication → PostgreSQL | Extraction résultats SQL, upsert atomique, version et fraîcheur |
| Kafka → consommateurs | Événements idempotents après publication, pas un flux temps réel Bien'ici |
| OpenMetadata → sources | Connecteurs/artefacts dbt, API et identités lecture seule ; lineage vérifié |
| Frontend → FastAPI / agent | REST, réponses agent via interface backend |
| LangGraph → MCP → services | Outils typés, autorisés, lecture seule par défaut |
| Agent → état / documents | Checkpoints PostgreSQL ; objets via service autorisé |

## 7. Agents et stockage des connaissances
SeaweedFS conserve originaux autorisés, plans, textes et rapports ; extraction, chunking et embeddings par pipeline documentaire ; pgvector indexe passages et références, Neo4j relie entités vérifiées. LangGraph orchestre capacités recherche, finance, géographie, réglementation, aménagement et négociation ; pas nécessairement six agents autonomes. Checkpoints PostgreSQL, LLM via API ou local, outils MCP à permissions minimales. Calculs Python hors LLM ; sources, dates, incertitudes, validation humaine, contrôle des injections et budget. OpenMetadata peut exposer contexte métier via MCP après contrôle des droits ; aucun accès direct administrateur aux bases.

## 8. Déploiement, sécurité et exploitation
MVP local Docker Compose, réseaux privés, frontend/API seuls exposés selon besoin ; séparation logique ingestion, stockage, données, application et administration. IAM de service, secrets hors Git, TLS production, sauvegardes hors domaine de panne et restauration des objets, métadonnées Hive/Iceberg, PostgreSQL, graphe et catalogue de gouvernance. Un nœud = point unique de panne ; réplication != sauvegarde. Hébergement de référence approuvé : OVHcloud France, VPS auto-hébergé et sauvegarde quotidienne indépendante sur Object Storage S3 ; un second VPS Analytics sélectif pour PoC, pas de stack cible permanente garantie. AWS complémentaire pour exercices temporaires IaC, sans dépense ni multi-cloud permanent implicites. Voir FINOPS.md. Le disque du VPS et l'archive externe ne sont pas un volume unique ; tester restauration et stratégie d'extension. Logs/run IDs, métriques de fraîcheur/complétude, alertes et contrôle des coûts. Cloud : OVHcloud retenu en orientation, validation de disponibilité, coûts et réseau avant provisionnement ; Terraform/Kubernetes/Helm, GitHub Actions/GitOps, Prometheus/Grafana. Ne pas déployer tout en permanence sous 100 EUR/mois ; étudier dimensionnement et extinction des environnements. Protection données privées et séparation des droits sur documents et artefacts. Ted détaille réseau, ports, DDL, secrets, versions, RPO/RTO et sizing dans LLD/ARCH-002.

## 9. Validation et séquencement
| Jalon | Preuves |
|---|---|
| S01 | Revue HLD/ADR, alternatives, réseau et risques |
| S02–S06 | PoC S3, deux flux, reprise, tests dbt, catalogue |
| S07–S12 | DVF, médianes, géospatial, simulation et négociation |
| S13 | PoC Hive/Iceberg/S3/Dremio/dbt ; compatibilité, schéma, persistance, benchmark |
| S14–S15 | Kafka ; OpenMetadata avec lineage/qualité ; étude entrepôt cloud |
| S16–S20 | RAG, vision, Neo4j, MCP, LangGraph évalués |
| S21–S24 | Déploiement, sécurité, charge, restauration, FinOps, DAT |

Avant clôture ARCH-001 : Ted challenge les choix, explique les flux, identifie SPOF et frontière de sécurité, propose réseau et plan de tests, confirme le découpage et les risques. Les PoC futurs ne sont pas déclarés réussis. En cas d'échec de compatibilité, maintenir le MVP PostgreSQL et soumettre une alternative cataloguée au PO.
