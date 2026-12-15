# Product Scope — v0.3
Date : 2026-12-15. Ticket PROD-001. Cadrage approuvé par Ted ; revue du livrable à formaliser. Référence : [PRD](PRD.md).

## 1. Contexte métier
Tension locative en Île-de-France ; étudiants et jeunes actifs recherchent des chambres meublées accessibles. Les investisseurs doivent identifier des biens transformables en colocation, sans compromettre la conformité.

## 2. Problématique client
La recherche, la comparaison des prix, l'évaluation des charges et loyers, l'aménagement et les calculs financiers sont dispersés. Centraliser les informations et expliciter leurs incertitudes pour faciliter la décision d'achat.

## 3. Objectifs métier
Identifier, comparer au marché réel (DVF), négocier, évaluer le potentiel d'aménagement, les loyers et l'attractivité, simuler le cash-flow et produire un dossier sourcé. Aucun gain ni occupation garantis.

## 4. Utilisateurs cibles
Investisseur en colocation (persona principal), analyste vérifiant comparables et hypothèses, administrateur supervisant collecte et qualité.

## 5. Parcours
Recherche → fiche → comparaison DVF/charges/loyers → scénarios de chambres → accessibilité → simulation/négociation → contrôles et dossier. L'agent IA arrive en phase avancée.

## 6. Périmètre MVP
Toutes les communes du 94. Appartements anciens actifs, >=75 m², DPE A–D. Budget total acquisition initial 130–180 kEUR, distinction prix/frais/travaux. Recherche ±20 % autour du prix recherché (conversion et bornes à détailler) ; signalement hors budget. Vendu occupé et copropriété en difficulté : signalement sans exclusion automatique. Deux batchs Bien'ici à minuit, full load puis incréments, historique, réconciliation, catalogue, tri prix/m², qualité et provenance.

Module média MVP sous réserve de droits : références, téléchargement incrémental, stockage privé SeaweedFS, miniatures, métadonnées PostgreSQL et galerie ; analyse IA à la demande en M3. Les erreurs médias ne bloquent pas le catalogue.

## 7. Hors MVP
DVF avancé, médianes géospatiales de loyers et charges, simulation, négociation et mobilité (M2) ; Lakehouse, gouvernance, Kafka, RAG, vision, graphe et agents (M3) ; industrialisation Cloud (M4). Fiscalité LMNP ultérieure. Leboncoin et La Carte des Colocs non retenus. Pas d'achat ni d'offre automatiques.

## 8. Règles métier
- Collecte vente/location indépendante ; première exécution sans plafond métier, ensuite fenêtre bornée, tri récent et pagination exhaustive, watermark et recouvrement 48 h, réconciliation hebdomadaire. Respecter les droits et quotas.
- Python ingère ; dbt qualifie, déduplique et historise. Annonce retirée masquée, conservée en zone historique logique selon droits ; SOLD/RENTED seulement avec preuve. Panne ou absence d'un incrément non assimilée à un retrait.
- Chambre : privilégier type/description explicites, prix/surface/pièces comme indices ; cas ambigu exclu des médianes ; HC/CC distingués, pas de mélange logement entier/coliving non comparable.
- Charges : médiane mensuelle au m², similaires à 1 km maximum, surface ±20 % et prestations comparables si connues ; alerte si supérieur. Loyers : médiane des loyers affichés par chambre à 1 km maximum ; effectif, période, provenance et confiance.
- Pas de plafond de charges, ni de nombre de chambres, de budget travaux, de cash-flow ou rentabilité minimal. Pas d'obligation produit de salon ; bail individuel privilégié, conformité et sécurité à vérifier. Pas de taux de vacance imposé ; saisie optionnelle. Calculs financiers déterministes.
- Afficher informations inconnues et distinguer données observées, estimées et déclarées.

## 9. Sources et données
Bien'ici vente/location (accès autorisé non établi ; fixtures synthétiques seulement tant que bloqué), Géo API Gouv, DVF, ADEME, INSEE, IDFM, OSM, Géorisques, ANIL/OLAP pour contexte, Légifrance, copropriétés et fiscalité locale, documents fournis. Renseigner prix négocié, financement, taxe foncière exacte, travaux, ameublement, charges, nombre de chambres et loyers si besoin ; provenance de toute correction. Catalogue des sources : champs, quotas, droits, clés, fréquence, volume, dates et couverture.

## 10. KPI et exigences non fonctionnelles
| Indicateur | Cible de cadrage |
|---|---|
| Référentiel communes | 100 % du 94 |
| Respect filtres mart / doublons | 100 % / 0 doublon technique |
| Collectes | Quotidiennes ; complétude et fraîcheur mesurées |
| Capacité annonces | 5 000 MVP / 50 000 cible, hypothèses |
| Utilisateurs simultanés | 20 |
| API catalogue | p95 <= 500 ms sur charge définie |
| Disponibilité mensuelle | 99 % après déploiement |
| RPO / RTO | 24 h / 4 h après prise en charge |
| Budget Cloud | <= 100 EUR/mois |
| Estimations/calculs | Sources ou hypothèses, cas de référence testés |
Cibles non mesurées ; définir scénarios de test, taux de couverture réelle et seuils d'échantillons en ARCH-002/DATA-QUAL-001.

## 11. Hypothèses et contraintes
4 h/jour, 20 h/semaine ; 24 sprints/480 h prévisionnels. Local-first Docker, SeaweedFS S3, PostgreSQL, dbt-postgres ; cible Dremio Community, Iceberg, Hive Metastore, OpenMetadata, agents. OVHcloud hébergeur de référence, AWS pour exercices temporaires ; choix techniques et tarifs sous réserve de preuve. Photos : hypothèses 15 × 500 kB, historique/rétention et capacité à mesurer. Confidentialité, licences, accès autorisés et absence de promesses financières.

## 12. Questions ouvertes
- Confirmer modalités exactes de conversion budget total/prix cible et bornes ±20 % ; frais selon données saisies.
- Vérifier droit et faisabilité Bien'ici (vente/location, dates, pagination, couverture, géolocalisation et charges).
- Définir effectifs minimaux des médianes, périodes de référence et destinations parisiennes.
- Mesurer volumes vente/location, rétention conforme, charge, coûts et conditions de reprise ; vérifier les textes applicables aux baux individuels.
- Valider chaîne technique S3/Iceberg/Hive/Dremio Community/dbt et lineage OpenMetadata par PoC.
