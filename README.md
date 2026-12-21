# 🚕 RideFlow — demande de taxis à New York sur Microsoft Fabric

Projet de groupe du module **Design of Cloud Data-Driven Applications** (UIR, 2026–2027), encadré par **Pr. Ibrahim Rahhal**.

**Équipe :** Salma Aouami · Zineb Arrami · Hiba Arbaoui · Marwa Ayyadi

## Le problème

Un opérateur de taxis à New York veut savoir **où** et **quand** placer ses chauffeurs, et repérer un **pic de demande** au moment où il arrive. RideFlow combine l'historique des courses, la météo et un flux de courses en direct pour y répondre.

## L'architecture

![Architecture](architecture/rideflow_architecture.png)

| Chemin | Comment |
|---|---|
| **Batch** | Pipeline Data Factory → Lakehouse (Bronze) → Spark (Silver, Gold) → Power BI |
| **Temps réel** | Eventstream → Eventhouse → requêtes KQL |
| **Machine Learning** | Table Gold → Random Forest suivi avec MLflow → table `gold_predictions` |

## Les données (100 % réelles)

| Source | Format | Volume |
|---|---|---|
| NYC TLC — courses Yellow Taxi (janvier 2025) | Parquet | 3,47 M lignes |
| NYC TLC — zones de taxi | CSV | 265 zones |
| API Open-Meteo (archive) | JSON | 744 heures |
| Échantillon Yellow Taxi (Fabric) | événements JSON | ≈ 2 000 / min |

## Les résultats en bref

- **233 429** courses invalides retirées (6,7 %) → **3 241 797** courses propres
- Table Gold : **91 545** lignes (zone × heure), sans perte de courses
- Pic de demande vers **17 h–19 h** ; zones les plus demandées : **Midtown, Upper East Side, JFK**
- Sous la pluie : environ **+30 % de courses par heure**
- Modèle ML v2 : **MAE 11,3** contre **11,5** pour la baseline

## Contenu du dépôt

```
rideflow/
├── README.md
├── architecture/   schéma d'architecture (PNG, SVG)
├── notebooks/      nb_silver_gold.ipynb, nb_ml_demand.ipynb
├── pipeline/       description du pipeline pl_ingest_rideflow
├── kql/            requêtes temps réel
├── powerbi/        mesures DAX et description du rapport
└── docs/           rapport technique (PDF)
```

## Reproduire le projet

1. Créer un espace Fabric (capacité d'essai) et un Lakehouse `lh_rideflow`.
2. Créer le pipeline `pl_ingest_rideflow` comme décrit dans `pipeline/`.
3. Importer les deux notebooks (`notebooks/`) et leur attacher `lh_rideflow`.
4. Lancer le pipeline : les tables `silver_trips` et `gold_hourly_demand` sont créées.
5. Créer l'Eventstream (exemple *Yellow Taxi*) vers l'Eventhouse `eh_rideflow`, table `taxi_stream`, puis lancer les requêtes de `kql/`.
6. Lancer `nb_ml_demand`.
7. Créer le modèle sémantique `sm_rideflow` sur `gold_hourly_demand`, ajouter les mesures de `powerbi/`, puis le rapport.

## Convention de nommage

`lh_` Lakehouse · `pl_` pipeline · `nb_` notebook · `es_` Eventstream · `eh_` Eventhouse · `sm_` modèle sémantique · `rpt_` rapport · `exp_` expérience ML · `conn_` connexion

## Sécurité

Aucun secret dans ce dépôt : toutes les sources sont publiques et sans clé. Les contrôles (rôles, alertes, lignage, approbation, Key Vault, Purview, Azure Policy) sont détaillés dans le rapport.

## Nettoyage

Après la démo : désactiver la planification et l'Eventstream, supprimer les éléments de l'espace, puis l'espace et les connexions HTTP, avant la fin de l'essai (mi-février 2027).
