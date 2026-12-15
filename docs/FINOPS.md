# FinOps — REIP
Version 0.2 | 15 décembre 2026 | ARCH-002 | Orientation OVHcloud approuvée par Ted, devis et mesures à valider.
Références : [HLD](HLD.md), [PRD](PRD.md), [SIZING](SIZING.md). Enveloppe 100 EUR/mois TTC, aucune commande ni infrastructure provisionnée.

## 1. Stratégie et choix d'hébergement
OVHcloud France retenu comme hébergeur principal de référence pour auto-hébergement Docker ; AWS complémentaire pour exercices temporaires Terraform/IaC, sous plafond et après arbitrage. Hetzner, Scaleway et hyperscalers restent comparatifs, pas un multi-cloud permanent. Développement local, DEV/STAGING à la demande, MVP permanent si nécessaire. Un VPS mensuel reste généralement facturé à l'arrêt ; pour calcul éphémère choisir offre horaire, exporter les preuves et supprimer les ressources facturées. Ne pas déployer en permanence toute la cible sous 100 EUR.

## 2. Comparatif de référence
Prix relevés lors de l'étude du 15/12/2026, repris à titre indicatif ; non revérifiés au moment de ce commit. Conditions, taxes, durée d'engagement, disponibilité, régions, CPU partagé, débit et sauvegarde à vérifier avant commande.
| Offre | vCPU | RAM | Disque | Prix mensuel indicatif |
|---|---:|---:|---:|---|
| OVHcloud VPS-4 | 8 | 24 Go | 200 Go | 23,95 EUR TTC à partir de |
| Hetzner CX53 | 16 | 32 Go | 320 Go | 29,49 EUR HT, disponibilité à confirmer |
| Scaleway Dedibox VPS | 16 | 32 Go | 320 Go | 89,99 EUR HT |
| AWS Lightsail | 8 | 32 Go | 640 Go | 164 USD HT |

Ce ne sont pas des offres strictement équivalentes. GCP/Azure non chiffrés en détail. OVHcloud retenu pour coût et simplicité, pas une preuve du meilleur prix universel. Sauvegarde hebdomadaire incluse dans l'offre de référence : insuffisante seule pour RPO 24 h.

## 3. Scénario de déploiement
- VPS 1 core : Airflow, SeaweedFS, PostgreSQL/PostGIS/pgvector selon phase, Python/dbt, FastAPI et Next.js ; LangGraph/MCP/LangChain selon capacité mesurée. 8 vCPU/24 Go/200 Go au départ, stockage 200–300 Go à étudier. Media Management sous réserve de droits.
- VPS 2 Analytics : même offre indicative ; Dremio Community, Hive Metastore, Spark, OpenMetadata, Kafka, Neo4j en profils sélectifs. Les dépendances et pics ne sont pas tous simultanés ; certains PoC pourront requérir une VM temporaire plus grande. Vérifier prérequis Dremio et capacité disque/RAM.
- Object Storage OVHcloud S3 : sauvegardes quotidiennes indépendantes, éventuellement archivage via pipeline explicite ; séparation des identités et domaines de panne autant que possible, test de restauration. SeaweedFS reste stockage principal. Pas de stockage externe implicitement monté dans SeaweedFS ; le coût de volumes actifs additionnels doit être chiffré.
- LLM via API, analyse multimodale à la demande, pas de GPU permanent.

## 4. Stockage des photos et archives
Référence tarifaire Standard One-Zone : environ 0,0071 EUR HT/GiB/mois, TVA 20 % supposée ; hors requêtes, transfert, restauration et autres classes ou frais selon offre. 
| Stockage externe | EUR TTC/mois arrondis |
|---|---:|
| 100 GiB | 0,85 |
| 500 GiB | 4,26 |
| 1 TiB (1024 GiB) | 8,72 |
| 2 TiB | 17,45 |
| 5 TiB | 43,62 |

Les hypothèses médias (15 images de 500 kB) donnent 37,5 GB au MVP et 375 GB cible pour les originaux courants ; rétention, miniatures et sauvegardes peuvent multiplier le volume. Ne pas confondre GB décimaux et GiB binaires. Estimation 1 TiB de sauvegardes/archives, pas garantie de capacité annuelle ; surveiller versions, copies, egress et restauration. Chiffrer le stockage actif supplémentaire dès que le disque local s'approche des seuils. Voir SIZING.md.

## 5. Budget mensuel (scénario de référence)
| Poste | EUR TTC/mois |
|---|---:|
| VPS core | 23,95 |
| VPS Analytics | 23,95 |
| Object Storage 1 TiB | 8,72 |
| Enveloppe LLM/embeddings/API externes | 20,00 |
| Domaine/réseau/monitoring (hypothèse) | 5,00 |
| Total prévisionnel | 81,62 |
| Marge sous plafond 100 EUR | 18,38 |

MVP un VPS sans IA ni Analytics avec 1 TiB d'archives et divers : 37,67 EUR. Deux VPS + 2 TiB + API + divers : 90,35 EUR. La marge couvre les aléas/PoC éventuels mais pas forcément stockage actif supplémentaire, serveur plus gros, trafic photos, TVA variable, HA ou droits payants sur données commerciales. Si coût réel >100, ajuster profils, rétention autorisée, fréquence d'usage des PoC et taille après revue ; ne pas sacrifier sauvegardes ou sécurité. Aucun coût de production complète garanti. Matériel, électricité locale et temps de Ted hors plafond d'hébergement.

## 6. Modèle et maîtrise des dépenses
- Coût = forfaits + heures x tarif horaire + volumes actifs + objets/snapshots + requêtes + egress + sauvegardes + licences + taxes. Comparer offres réellement disponibles ; coût horaire illustratif 0,40 EUR/h x 50 h =20 EUR, pas un prix fournisseur.
- IA : tokens entrée/1M x prix entrée + tokens sortie/1M x prix sortie + embeddings + vision + outils/API. Exemple fictif 200 dossiers/mois x (40k entrée, 10k sortie), tarifs 1 et 4 EUR/M =16 EUR hors extras. Comptabiliser l'ensemble des appels de chaque run, images et retries ; plafonds par run et mois, analyse photos uniquement sur biens sélectionnés et autorisés. Prix et tokens des images à mesurer selon modèle/résolution ; les 20 EUR ne sont pas une garantie.
- Stockage : déduplication SHA-256, téléchargement incrémental, miniatures, mesure GB-mois/egress et rétention autorisée. Contrôler stockage actif ET backup ; ne pas retélécharger toutes les images à chaque batch.
- Tags projet/env/owner, suivi hebdomadaire, seuils globaux 50/80/100 EUR. À 80 : arbitrage avant nouvelles dépenses ; à 100 : quotas/coupe-circuits quand possible, préserver sauvegardes et sécurité, avertir PO. Une alerte n'est pas un plafond garanti.
- CI builds reproductibles, cache raisonnable, registry nettoyé selon politique ; IaC création/destruction, vérifier volumes/IP/ressources orphelins. AWS seulement sur enveloppe restante approuvée, destruction après exercice.

## 7. Validation
Ted valide région et offre, prix TTC réels, capacité et coûts pessimistes, métriques PoC, transfert/restauration média, réseau privé et sauvegarde indépendante. ARCH-002 en revue, aucune preuve d'exécution ou facture. Revoir après S02/S04/S13/S15/S20/S23 ; PoC ou production hors budget soumis à arbitrage.

## Sources de l'étude de référence
- https://www.ovhcloud.com/fr/vps/
- https://www.ovhcloud.com/fr/public-cloud/object-storage/
- https://www.hetzner.com/cloud/
- https://www.scaleway.com/fr/tarifs/dedibox-vps/
- https://aws.amazon.com/fr/lightsail/pricing/
