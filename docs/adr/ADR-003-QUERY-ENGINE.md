# ADR-003 — Query Engine OLAP
Version 0.1 — 2026-12-15 — ARCH-001. Dremio Community retenu en orientation ; validation technique en attente.

## Contexte
Séparer OLAP historique et OLTP applicatif, conserver dbt et catalogue Iceberg, budget Cloud global 100 EUR/mois. PostgreSQL suffit au MVP ; Lakehouse S13.

## Alternatives
| Option | Arbitrage |
|---|---|
| Dremio Community + dbt-dremio | Retenu pour moteur SQL et préférence Ted ; qualifier connecteur Hive, S3 et matérialisations |
| Trino + dbt-trino | Alternative ouverte si blocage ; non ajouté au socle |
| Dremio Enterprise | Fonctionnalités supplémentaires dont REST Catalog selon édition ; coût non validé, non retenu |
| PostgreSQL | Moteur dbt du MVP et repli de service ; pas remplacement automatique du Lakehouse |

## Décision
Dremio Community lit et interroge tables Iceberg enregistrées dans Hive Metastore et stockées sur SeaweedFS. dbt-dremio soumet les modèles et tests au moteur ; vérifier quelles matérialisations/écritures sont supportées sur l'édition et versions choisies. Spark réservé aux traitements justifiés ou écriture Iceberg si nécessaire et compatible, avec responsabilité explicite. Publication des résultats vers PostgreSQL par job Python/Airflow ; l'application et agents n'ont pas besoin de droits administratifs Dremio. OpenMetadata documente le lineage via intégration ou artefacts dbt.

## PoC
- Épingler versions et vérifier licences/édition, connecteur Hive et opérations S3.
- Lire une table Iceberg créée via Spark ou moteur compatible, comparer résultats SQL de référence.
- Exécuter modèles/tests dbt-dremio (vues et tables si supportées), mesurer et documenter limitations ; contrôler évolution de schéma et accès concurrent.
- Mesurer p95/CPU/RAM/disque et comparer au MVP PostgreSQL sur volumes représentatifs ; preuve reproductible.
- Tester publication atomique vers PostgreSQL, droits lecture seule, panne et reprise ; ne pas exposer de mart partiel.
- Documenter coût et repli si incompatibilité ; aucun résultat n'est présumé acquis.

## Références
https://docs.dremio.com/editions/
https://docs.dremio.com/current/data-products/deploy-with-dbt/
https://trino.io/
