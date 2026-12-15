# ADR-001 — Object Storage
Version 0.2 — 2026-12-15 — ARCH-001. Décision d'orientation approuvée par Ted ; validation technique en attente.

## Contexte et critères
Stocker JSON/CSV/Parquet, annonces historisées, documents et artefacts IA autorisés. API S3, open source, local Docker, portabilité Cloud, persistance, permissions, sauvegarde indépendante, budget global 100 EUR/mois. Capacité 5 000/50 000 annonces à mesurer.

## Alternatives
| Option | Atouts | Risques / décision |
|---|---|---|
| SeaweedFS | Apache 2.0, interface S3, stockage distribué | Retenu ; compatibilité et exploitation à tester |
| RustFS | Apache 2.0, S3 | Alternative ; maturité et intégrations à qualifier |
| Garage | Léger, distribué | Couverture API S3 requise à vérifier |
| Ceph RGW | Mature, distribué | Complexité potentiellement disproportionnée |
| MinIO | API S3 connue | Maintenance/licence/distribution à qualifier ; non retenu |
Comparaison qualitative, aucun benchmark réalisé.

## Décision et conséquences
SeaweedFS remplace MinIO. MVP : Bronze sur S3, chargement explicite PostgreSQL et dbt-postgres. Cible : Iceberg sur SeaweedFS, Hive Metastore et Dremio Community (ADR-002/003), sans dépendance au catalogue REST natif SeaweedFS. Photos, plans, documents et artefacts IA via service autorisé ; originaux et miniatures privés, références et états SQL, déduplication SHA-256 et téléchargement incrémental si droits établis ; pgvector et checkpoints PostgreSQL séparés. Découplage stockage/calcul mais service à sécuriser, monitorer et restaurer. Les droits Bien'ici restent bloquants ; fixtures synthétiques. Réplication non équivalente à une sauvegarde.

## PoC et preuves
- Déploiement reproductible avec version épinglée et healthcheck.
- Boto3 création/listage bucket, PUT/GET/LIST/DELETE et pagination, intégrité checksum.
- Persistance après redémarrage, identité ingestion/lecture limitée et refus accès non autorisé.
- Mesures CPU/RAM/disque/débit/latence sur objets synthétiques représentatifs ; montée en charge 5 000/50 000.
- Sauvegarde indépendante données/métadonnées et restauration chronométrée ; RPO 24 h/RTO 4 h après prise en charge à démontrer.
- Tester médias synthétiques : reprise téléchargement, réutilisation d'objets identiques, droits, URL signée courte ou API, purge et restauration ; mesurer trafic/stockage.
- Portabilité par endpoint S3 configurable ; S13 lecture/écriture Iceberg via Hive et Dremio/dbt selon opérations supportées.
PoC S3 MVP bloquant en S02–S04 ; échec Lakehouse n'empêche pas MVP PostgreSQL. Ted fournit configurations, tests et mesures et confirme ou soumet repli.

## Références
https://github.com/seaweedfs/seaweedfs
https://github.com/rustfs/rustfs
https://docs.dremio.com/editions/
