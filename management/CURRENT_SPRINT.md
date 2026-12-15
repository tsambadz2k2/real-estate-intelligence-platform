# Current Sprint — S01 — v0.3
Objectif : cadrage métier et architecture justifiée. Capacité 20 h, 5 journées de 4 h, lundi–vendredi. Dates effectives et temps consommé à renseigner par Ted/Dot ; aucune charge réelle inventée.
Références : [PRD](../docs/PRD.md), [Backlog](BACKLOG.md), [Roadmap](ROADMAP.md).

| Ticket | Charge | Statut | Livrable / preuve |
|---|---:|---|---|
| PROD-001 | 4 h | En revue | PRODUCT_SCOPE.md, décisions métier et questions ouvertes |
| ARCH-001 | 6 h | En revue | HLD.md, ADR-001/002/003, justification et revue par Ted |
| ARCH-002 | 4 h | En revue | [SIZING.md](../docs/SIZING.md), [FINOPS.md](../docs/FINOPS.md), hypothèses photos et OVHcloud approuvées ; mesures et revue à formaliser |
| MGMT-001 | 2 h | À faire | RISKS.md, accès sources et plan de qualification |
| Revue/corrections/réserve | 4 h | À faire | Compte rendu de revue, décisions et actions |
| Total | 20 h | | |

## Ordre de travail
J1 PROD-001 ; J2 ARCH-001 ; J3 ARCH-001 2 h puis ARCH-002 2 h ; J4 ARCH-002 2 h puis MGMT-001 2 h ; J5 revue 4 h. Réviser selon avancement réel. Brouillons livrés ne valent pas validation finale. Ted reste architecte et seul implémenteur.

## Points de contrôle
- Revoir le scope et expliciter budget total/prix recherché, frais, échantillons et données incertaines.
- Challenger HLD MVP/cible, communication des composants, réseau et SPOF ; justifier SeaweedFS, Hive Metastore, Dremio Community, OpenMetadata.
- Revoir SIZING/FINOPS : ressources, photos, stockage utile/historique, offre OVHcloud et sauvegardes ; coût <=100 EUR/mois, plan de tests 20 utilisateurs, p95 500 ms, disponibilité 99 %, RPO 24 h/RTO 4 h. Ted valide les hypothèses, les écarts et le plan de mesure ; aucune charge réelle ni benchmark inventés.
- Bloquant production : autorisation Bien'ici et faisabilité vente/location. PoC Lakehouse et gouvernance à planifier en S13/S15, pas à déclarer réussi maintenant.
- Dot suit preuves, heures et blocages. PO valide livrables lors de la revue. Pas de développement de fonctionnalités avant cadrage suffisant.
