# ADR-002 — Iceberg Catalog et gouvernance
Version 0.1 — 2026-12-15 — ARCH-001. Orientation approuvée ; PoC et revue en attente.

## Contexte
Catalogue technique obligatoire pour partager les tables Iceberg entre moteurs ; catalogue de gouvernance distinct pour recherche, glossaire, provenance, qualité, lineage et contexte des agents. Dremio Community conservé, pas de licence Enterprise présupposée.

## Options
| Option technique | Arbitrage |
|---|---|
| Hive Metastore | Retenu : intégration Dremio Community documentée à qualifier ; service et base de métadonnées supplémentaires |
| SeaweedFS REST Catalog | Moins de services mais connecteur REST générique Dremio Community non présumé disponible |
| Apache Polaris | REST standard et gouvernance des accès ; non retenu avec contrainte édition Community |
| Nessie | Alternative à qualifier selon versions/édition |
| AWS Glue | Option Cloud, dépendance fournisseur et coûts ; non retenu localement |

## Décision
Hive Metastore = catalogue technique, source de vérité des pointeurs de tables ; Iceberg conserve ses métadonnées et fichiers dans SeaweedFS. OpenMetadata = catalogue de gouvernance, sans fonction d'autorité sur les commits Iceberg. Déploiement progressif S13 puis S15. Choisir et épingler versions après PoC ; accès privé, identités minimales, sauvegarde indépendante de la base Hive et métadonnées d'OpenMetadata. Un catalogue technique principal ; pas de synchronisation concurrente entre catalogues. OpenMetadata expose éventuellement des métadonnées aux agents via MCP avec contrôle d'accès.

## Critères d'acceptation
S13 : créer namespace et table Iceberg via moteur compatible, retrouver la même table dans Dremio Community, lire et actualiser selon opérations supportées, valider évolution de schéma, reprise après redémarrage et restauration du catalogue ; vérifier stockage S3 personnalisé et permissions. S15 : ingestion métadonnées Dremio/PostgreSQL ou artefacts dbt, glossaire, tests de qualité, lineage source→mart vérifié sur un exemple ; signaler couverture manquante. Mesurer ressources et coûts ; ne pas affirmer l'intégration sans preuve.
Si blocage : garder MVP PostgreSQL, présenter alternatives cataloguées et chiffrées, arbitrage PO avant changement.

## Références de qualification
https://docs.dremio.com/editions/
https://iceberg.apache.org/docs/latest/
https://hive.apache.org/
https://docs.open-metadata.org/
