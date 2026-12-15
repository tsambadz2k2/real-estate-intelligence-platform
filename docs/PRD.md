# Real Estate Intelligence Platform — PRD v0.2

Date : 2026-12-15. Statut : référentiel produit initial actualisé ; hypothèses à qualifier en S01.
Product Owner : ChatGPT. Responsable de la conception et de l'implémentation : Ted — Data & Cloud Engineer / Solution Architect. Scrum Master : Dot.

## 1. Vision
La plateforme aide les investisseurs spécialisés dans la colocation meublée en Île-de-France à identifier des appartements à acquérir, évaluer leur potentiel d'aménagement, comparer leur prix au marché réel, négocier un prix d'achat et simuler leurs revenus et charges. Elle vise une exploitation rentable compatible avec les besoins de logement des étudiants et jeunes actifs, la qualité de vie des occupants et les règles applicables.
Le périmètre initial couvre toutes les communes du Val-de-Marne (94), avec extension ultérieure à l'Île-de-France. Le projet est un démonstrateur industrialisé, non un service bancaire certifié ni une expertise immobilière, juridique ou technique opposable.

## 2. Utilisateurs et parcours
- Investisseur : recherche, consulte une fiche, compare des biens, configure ses hypothèses de financement et d'aménagement, consulte une estimation de marché et une stratégie de négociation, exporte une étude.
- Analyste : vérifie les sources, comparables, hypothèses de loyers et risques ; corrige les données déclaratives.
- Administrateur : surveille les collectes, la fraîcheur, les droits et la qualité des données.
Parcours cible : trouver → comparer/négocier → évaluer l'aménagement et la demande → simuler → vérifier la conformité → produire un dossier sourcé.

## 3. MVP — catalogue (S01–S06)
- Référentiel exhaustif des communes du 94 par code INSEE.
- Collecte Python quotidienne à minuit Europe/Paris des annonces de vente par commune ; pagination, reprise, logs, données brutes conservées et droits vérifiés. Pas de filtres métier codés dans le collecteur.
- dbt sélectionne les appartements anciens actifs, surface >= 75 m², DPE A/B/C/D, prix affiché de 130 000 à 180 000 EUR inclus. Les valeurs inconnues restent en amont et sont exclues de ce mart ; la qualification de l'ancien doit être documentée.
- Catalogue FastAPI et Next.js/React : commune, prix, surface, pièces/chambres si disponibles, DPE, prix/m², date, lien source et photos uniquement autorisées ; tri par défaut prix/m² croissant puis identifiant stable, filtres, pagination, états vide/erreur/chargement.
- Identifiant source stable, réexécution sans doublons, historique des changements, dates de première et dernière observation. Une collecte partielle ou en échec ne prouve pas le retrait d'une annonce.
- Acceptation : démonstration de bout en bout sur données autorisées ou fixtures clairement signalées, tests des bornes et du rejeu, rapport de couverture des communes.

## 4. Incrément métier — investissement et négociation (S07–S12)
### 4.1 Valeur de marché
Comparer le prix demandé aux ventes réellement observées (DVF). Identifier les transactions comparables par type, surface, localisation et période. Hypothèses initiales à tester : rayon 500 m–1 km, surface ±20 %, 24 derniers mois disponibles, objectif de 10 comparables. Élargissement explicite en cas de faible échantillon ; pas d'estimation fiable si données insuffisantes. Méthode statistique explicable, nombre et date des comparables, fourchette, limites et validation sur ventes historiques hors échantillon. Traiter les mutations multi-lots et ne pas confondre prix de vente et prix affiché.

### 4.2 Observatoire des loyers par chambre
Loyers bas/médian/haut par commune ou secteur, charges incluses ou non, meublé, période, effectif, provenance et niveau de confiance. Privilégier les données spécifiques aux chambres obtenues légalement ; ANIL/OLAP et baromètres autorisés servent de contexte, pas d'équivalence automatique entre loyer au m² du logement et loyer d'une chambre. Saisie manuelle et scénarios en cas de données manquantes.

### 4.3 Accessibilité et demande locative
Mesurer temps de trajet vers des destinations parisiennes explicites (heure et date de référence), transports, établissements d'enseignement et bassins d'emploi. Construire un indicateur explicable d'attractivité avec INSEE, IDFM et OSM selon accès. Les proxys démographiques ne constituent pas une mesure directe de demande ; aucune promesse de remplissage ou de délai de relocation. Afficher données manquantes et incertitude.

### 4.4 Simulateur financier
Scénarios paramétrables de 3 à 5 chambres (extensible), loyers hors charges, vacance, frais d'acquisition, travaux, ameublement, apport, mensualité avec assurance ou paramètres de prêt, charges copropriété, taxe foncière, énergie/eau/internet, assurances, gestion et entretien. Distinguer charges récupérables et non récupérables pour éviter le double comptage. Calcul déterministe Python : coût total, revenus, rentabilité brute, nette avant financement/impôt, cash-flow mensuel et annuel avant impôt, sensibilité et prix d'achat maximal pour un cash-flow cible. Fiscalité des revenus en extension après qualification ; ne pas inventer la taxe foncière exacte. Tester cas limites, absence de financement, taux nul, objectif impossible et incohérences de saisie.
Le loyer légal total, s'il est connu et applicable, limite les hypothèses ; sinon signaler que la conformité n'est pas établie. Pas de conseil d'investissement garanti.

### 4.5 Négociation
Distinguer prix affiché, valeur de marché estimée (et fourchette), prix d'acquisition maximal compatible avec l'objectif financier et prix d'offre envisagé. Afficher écart absolu et relatif, économie potentielle et impact de la négociation sur le cash-flow. Proposer une fourchette indicative argumentée par comparables, historique de prix et facteurs vérifiés (travaux, DPE, charges, documents). Ne pas assimiler une surévaluation à une remise certaine ; pas d'offre automatique au vendeur. Un mode élargi au-dessus du budget est un incrément, sans changer le filtre par défaut du MVP.

## 5. Incréments avancés — données et IA (S13–S20)
- Architecture Lakehouse et streaming : PoC Spark/Iceberg/Dremio mesuré, événements de changement Kafka et alertes rejouables, entrepôt cloud Snowflake ou BigQuery avec comparaison documentée ; streaming interne distinct de la collecte quotidienne.
- RAG réglementaire : indexer des sources autorisées et versionnées avec citations, date et territoire d'application ; LangChain et pgvector, Qdrant en benchmark facultatif. Vérifier décence, baux, encadrement du loyer, performance énergétique, copropriété et travaux selon régime juridique. Pour baux individuels, hypothèse de contrôle initiale : 9 m² et 20 m³ privatifs, ouverture/éclairage adaptés ; confirmer textes et exceptions en vigueur avant publication du moteur. Cuisine, WC, salle d'eau et espaces communs à contrôler ; le DPE A–D est un critère produit, non un résumé de la loi.
- Potentiel d'aménagement : extraire pièces, chambres, surfaces, ouvertures et sanitaires depuis descriptions, plans et photos autorisés ; explorer création de 1 à 3 chambres si plausible. Distinguer confirmé, potentiel et à vérifier ; sans données suffisantes ne pas conclure. Validation sur visite, plans cotés, contraintes du bâtiment et copropriété indispensable. Aucun plan de travaux certifié.
- Neo4j : relier biens, communes, transports et documents sans inventer des liens ; identifiants, provenance et vérification.
- MCP : outils métier contrôlés, typés et testés (recherche, comparables, loyers, géographie, calcul, documents). Playwright : parcours E2E autorisés, pas de contournement de protections.
- Agent LangGraph : orchestrer les outils, conserver état et checkpoints, produire dossier sourcé (hypothèses, comparables, négociation, scénarios, risques, inconnues), demander les informations manquantes et soumettre les actions sensibles à validation humaine. Aucun calcul financier confié au LLM.

## 6. Sources et faisabilité
Géo API Gouv (communes), DVF (ventes), ADEME (DPE), INSEE Melodi (démographie), IDFM PRIM (itinéraires, compte/quotas), OSM (POI, licence et limites), Géorisques (risques), ANIL/OLAP (loyers agrégés), Légifrance/PISTE (textes et accès), registres publics de copropriétés et fiscalité locale (partiels). Plans, charges, avis de taxe foncière et documents de copropriété : import volontaire autorisé.
Bien'ici, Leboncoin et La Carte des Colocs : accès et réutilisation automatisée à qualifier, aucune API commerciale supposée publique. Sans autorisation ou accès stable, fixtures synthétiques signalées ou source autorisée. Pas de contournement. Documenter endpoint/format, authentification, quotas, licence, fréquence, volumétrie, couverture, clés de jointure, échantillon et stratégie de repli dans SOURCE_CATALOG et DATA_FEASIBILITY.

## 7. Exigences transverses et architecture
- Local-first, services modulaires, Docker/Compose ; Python, SQL, Airflow, MinIO, PostgreSQL, dbt, FastAPI, Next.js/React. Technologies avancées introduites par besoin et ADR, pas de doublons de stack obligatoires.
- Ted produit HLD, LLD, DAT, ADR, réseau, sizing, chiffrage JH et FinOps. Comparer les alternatives, mesurer volumes/latences/coûts/erreurs et justifier cibles ; disponibilité et RPO/RTO non promis sans test.
- Terraform, Kubernetes/Helm, GitHub Actions, GitOps et observabilité ; un cloud principal choisi après benchmark et budget. Variantes AWS/GCP/Azure et Copilot Studio/Power Automate conditionnelles.
- Séparation collecte/stockage/transformation/API/IA ; contrats de données versionnés, tests, qualité, lineage, logs et reprise.
- Secrets hors Git, données financières fictives, RBAC et moindre privilège, authentification, chiffrement et audit avant exposition externe ; anonymiser les documents. Agent : lecture seule par défaut, citations, contrôles d'accès, anti-injection, tests de fuite et budget d'exécution.
- FinOps : coût estimé puis mesuré, quotas, alertes et arrêt des ressources de démonstration.

## 8. Critères de succès et gouvernance
MVP : couverture mesurée des communes, absence de doublons au rejeu, critères dbt testés, catalogue fonctionnel. Version métier : étude reproductible avec comparables, loyers sourcés ou déclarés, hypothèses explicites, calculs testés, incertitude et prix cible. Version IA : qualité évaluée sur corpus, sources et outils vérifiés, refus d'inventer, audit, déploiement démontré. Cibles quantitatives à définir en S01.
Ted implémente et documente ; le PO fixe le besoin, challenge les choix et accepte les livrables sur preuve ; Dot suit la capacité et les blocages. GitHub fait foi. Les extensions et changements de périmètre nécessitent arbitrage.
