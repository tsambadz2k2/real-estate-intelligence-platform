# Sizing — REIP
Version 0.2 | 15 décembre 2026 | ARCH-002 | Orientation approuvée par Ted, revue et mesures en attente.
Références : [HLD](HLD.md), [PRD](PRD.md), [PRODUCT_SCOPE](PRODUCT_SCOPE.md), [FINOPS](FINOPS.md), [CURRENT_SPRINT](../management/CURRENT_SPRINT.md). Les hypothèses ci-dessous ne sont pas des mesures.

## 1. Hypothèses et objectifs
- 5 000 annonces MVP, 50 000 cible, vente et location cumulées ; capacité de test, pas plafond de collecte ni volume observé.
- 20 utilisateurs simultanés (pas 20 requêtes/s). Deux flux à minuit Europe/Paris ; full load initial, incréments, recouvrement 48 h et réconciliation hebdomadaire.
- API catalogue p95 <=500 ms, disponibilité mensuelle 99 % (7 h 12 min d'indisponibilité sur 30 jours), RPO 24 h, RTO 4 h après prise en charge ; budget Cloud 100 EUR/mois.
- JSON moyen 20 kB (10–30 kB), changement 10 %/jour, 12 mois simulés ; 15 photos/annonce de 500 kB (hypothèses à mesurer). Conservation et usages des photos uniquement autorisés ; aucun taux de rotation réel connu.

## 2. Volumes bruts JSON
Unités décimales (1 GB = 10^9 octets). Full load = N x taille. Incrément = N x taux de changement x taille. Réconciliation : borne indicative avec 52 snapshots complets/an distincts des incréments, hors compression.

| Scénario | 5 000 | 50 000 |
|---|---:|---:|
| Full load 20 kB | 100 MB | 1 GB |
| Full load 10–30 kB | 50–150 MB | 0,5–1,5 GB |
| Incrément 10 % | 10 MB/j | 100 MB/j |
| Incréments 365 j | 3,65 GB | 36,5 GB |
| 52 snapshots hebdomadaires | 5,2 GB | 52 GB |
| Total brut an 1, initial inclus | 8,95 GB | 89,5 GB |
| Stress : full snapshot quotidien 365 j hors initial séparé | 36,5 GB | 365 GB |

Volumétrie stable, hors recouvrement watermark, rejeux et churn additionnel, DVF, WAL, logs, indexes, backups et fichiers Iceberg. Réconciliation via identifiants si possible. Mesurer octets réellement écrits ; limiter les doublons techniques sans perdre historique légitime.

## 3. Photos et plans
| Jeu courant | MVP | Cible |
|---|---:|---:|
| Annonces | 5 000 | 50 000 |
| Photos (15/annonce) | 75 000 | 750 000 |
| Originaux (500 kB/photo) | 37,5 GB | 375 GB |
| Photos + JSON initial | 37,6 GB | 376 GB |
| Miniatures illustratives (50 kB/photo) | 3,75 GB | 37,5 GB |
| Originaux + miniatures courants + JSON an 1 | 50,20 GB | 502 GB |

Les images ne sont pas recopiées lors de chaque snapshot JSON. Téléchargement seulement des médias nouveaux/modifiés si autorisé, déduplication SHA-256 après téléchargement, références PostgreSQL, miniatures WebP autorisées. Le taux de changement des annonces ne signifie pas que les photos changent à la même fréquence. Historique par version et purge conformes, pas de suppression automatique pour tenir le budget.

### Sensibilité à la rotation des images
Si chaque jour une fraction du stock initial de photos correspond à des fichiers nouveaux et uniques, tous conservés 365 jours, sans compression supplémentaire :
| Rotation journalière illustrative | Originaux MVP an 1 | Originaux cible an 1 |
|---|---:|---:|
| 0 % | 37,5 GB | 375 GB |
| 0,1 % | 51,2 GB | 511,9 GB |
| 1 % | 174,4 GB | 1 743,8 GB |

Formule : stock initial x (1 + 365 x taux). Hors miniatures, JSON, sauvegardes et autres données. La cible 1–2 TB est une enveloppe à étudier, pas une garantie ; rétention longue à 1 % peut la dépasser avec backups. Photographies originales 37,5 GB à transférer lors du full load MVP ; débit réel, quotas, trafic, taille et nombre à mesurer. Les droits Bien'ici restent à établir ; fixtures et références autorisées uniquement en attendant.

## 4. Ressources MVP (hypothèses de départ)
| Composant | vCPU indicatifs | RAM GiB | Disque/logique |
|---|---:|---:|---|
| Airflow (scheduler, API/UI, exécuteur ; base hors service) | 2 | 4 | logs |
| Python collecteurs/chargeur/dbt et jobs médias bornés | 2 | 2 | temporaire |
| SeaweedFS | 1 | 2 | objets Bronze/médias |
| PostgreSQL (métier + bases techniques distinctes) | 2 | 4 | staging, historique, marts, indexes, WAL |
| FastAPI | 1 | 1 | logs |
| Next.js | 1 | 1 | build séparé |
| OS, proxy, monitoring léger | 1 | 2 | système/images |
| Total indicatif | 10 | 16 | voir répartition |

Point de départ : 8 vCPU partagés/24 GiB/200 GB SSD (200 à 300 GB à étudier avec photos). Jobs bornés, concurrence limitée, 8 GiB de marge/cache. 10 vCPU indicatifs ne sont pas une réservation simultanée ; benchmark avec deux collectes, accès catalogue, miniatures et dbt. Démarrer les collectes à minuit et décaler traitements aval si besoin. Airflow Compose quickstart recommande au moins 4 GB à Docker ; adapter pour la production.

Exemple de répartition disque 200 GB au MVP, jeu courant et rotation faible : Bronze JSON 15, médias 45, PostgreSQL 25, système/images 25, logs/cache/temp 15, libre 75. Total 200 GB. Enveloppes indicatives, pas de partitions imposées. 45 GB de médias ne couvre pas forcément l'historique ; 70 % alerte, 80 % action, mesurer WAL/IO. Les sauvegardes externes et archives ne rendent pas le disque local extensible. Augmenter le disque, ajouter volume/serveur ou définir un vrai tiering avec références et restauration testées ; ne pas assimiler 1 Tio de backup à un disque monté par SeaweedFS. Revoir avant M2 (DVF) et M3 (Iceberg, documents, catalogues).

## 5. Cible et profils
| Composant supplémentaire | vCPU indicatifs | RAM GiB |
|---|---:|---:|
| Dremio mono-nœud de test | 8 | 16–24 |
| Hive Metastore + base métadonnées | 2 | 2–4 |
| Spark jobs bornés | 4 | 4–8 |
| OpenMetadata + DB + index de recherche + ingestion | 4 | 6–10 |
| Kafka mono-nœud de test | 2 | 2–4 |
| Neo4j | 2 | 2–4 |
| LangGraph/MCP/RAG hors inférence | 2 | 2–4 |
| pgvector (additionnel) | 1 | 1–2 |

35–60 GiB supplémentaires, 51–76 GiB avec MVP, hors OS supplémentaires. 64–96 GiB pour essais simultanés si mesures favorables ; deux VPS de 24 GiB ne suffisent pas à tout faire tourner simultanément. Profils core, lakehouse, governance, streaming, ai et monitoring. Sur le second VPS Analytics, Dremio/Hive peuvent déjà atteindre 18–28 GiB hors OS ; valider démarrage, mémoire et disque ou utiliser une instance plus grande temporaire. Pas d'HA présumée. Dremio 26.x standalone production documente 8 CPU/16 GB pour coordinateur minimum, 64 GB pour exécuteur minimum et 512 GB de volume KV ; OpenMetadata quickstart 6 GiB et 4 vCPU à Docker. Vérifier version, édition, dépendances et ressources avant PoC. LLM via API initialement, pas de GPU permanent. Dimensions locales à relever par Ted.

## 6. Réseau, charge et résilience
- Flux source HTTPS soumis à droits et quotas ; S3, SQL et Thrift internes. Mesurer débit et temps de batch, trafic média et egress. Accès média contrôlé (pas de buckets publics), thumbnails et chargement différé ; limiter concurrence, taille et retries. Ne pas confondre p95 API JSON avec temps de chargement des photos.
- Charge : 20 utilisateurs virtuels, mix proposé 70 % catalogue, 20 % détail, 10 % filtres lourds ; une action toutes les 2–5 s, 15 min après échauffement, données synthétiques à 5k puis 50k, cache chaud/froid et pendant ingestion. Tester galerie séparément (temps de chargement, erreurs, trafic). Mesurer p50/p95/p99, erreurs (objectif proposé <1 %), CPU/RAM/disque/IO et requêtes lentes.
- Ingestion : full load, incréments, trois rejeux, échec réseau/partiel, redémarrage, watermark inchangé après échec, publication atomique, couverture. Médias : fixtures, déduplication, reprise, échec isolé, mise à jour et purge autorisée. Objectif proposé données publiées avant 06h si source disponible, à valider.
- Reprise : sauvegarde quotidienne indépendante, restauration PostgreSQL et objets/manifestes + métadonnées des catalogues, chronométrer depuis prise en charge ; contrôler cohérence, intégrité, fraîcheur et redémarrage. Une sauvegarde fournisseur hebdomadaire ne suffit pas au RPO 24 h. Tester coût/temps du transfert média (le RTO peut devenir limitant).
- Disponibilité 99 % mesurée par sondes API/catalogue et fenêtre définie ; VPS unique = SPOF. Seuils proposés CPU/RAM >80 % durable, disque >70 %, p95 >500 ms.

## 7. Acceptation ARCH-002
Ted valide hypothèses, capacités de son poste, scénario Cloud, coût pessimiste et plan de mesure. Pas de résultats acquis ; calibrer S02–S06 puis S13–S23. Risques : droits photos et Bien'ici, charge concurrente, disque/historique, restauration, Dremio/Hive/SeaweedFS et OpenMetadata, budget. Arbitrer et rechiffrer avant dépassement ; aucun achat implicite.

## Références externes (étude initiale du 15/12/2026 ; à revalider)
- https://airflow.apache.org/docs/apache-airflow/stable/start/docker.html
- https://docs.dremio.com/current/deploy-dremio/other-options/standalone/system-requirements/
- https://docs.open-metadata.org/v1.12.x/quick-start/local-docker-deployment
