# Pipeline `pl_ingest_rideflow`

Pipeline Data Factory (Fabric) qui charge les données brutes dans la couche Bronze, puis lance le notebook Spark.

| Activité | Type | Source | Destination (Lakehouse `lh_rideflow`, Files) |
|---|---|---|---|
| `copy_trips` | Copier les données | HTTP `conn_tlc_http` → `https://d37ci6vzurychx.cloudfront.net` + `trip-data/yellow_tripdata_2025-01.parquet` | `bronze/trips/yellow_tripdata_2025-01.parquet` |
| `copy_zones` | Copier les données | HTTP `conn_tlc_http` + `misc/taxi_zone_lookup.csv` | `bronze/zones/taxi_zone_lookup.csv` |
| `copy_weather` | Copier les données | HTTP `conn_openmeteo_http` → `https://archive-api.open-meteo.com` + URL relative ci-dessous | `bronze/weather/weather_2025-01.json` |
| `run_silver_gold` | Notebook | `nb_silver_gold` | tables `silver_trips`, `gold_hourly_demand` |

- Format de fichier des 3 copies : **Binary** (copie du fichier tel quel).
- Authentification : **Anonyme** (sources publiques, aucun secret).
- `run_silver_gold` démarre seulement si les 3 copies ont réussi (liaisons « En cas de réussite »).

URL relative de la météo :

```
v1/archive?latitude=40.71&longitude=-74.01&start_date=2025-01-01&end_date=2025-01-31&hourly=temperature_2m,precipitation,wind_speed_10m&timezone=America%2FNew_York
```

## Planification
- Chaque **lundi à 02:00 (UTC)**, jusqu'au 31/01/2027.
- Notification e-mail aux 4 membres en cas d'échec.
- Durée d'une exécution complète : environ 2 minutes.

> Pour garder la définition JSON exacte : dans Fabric, ouvrir le pipeline → `{}` (Afficher le code JSON) → copier dans `pl_ingest_rideflow.json`.
