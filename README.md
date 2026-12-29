# Uber-like Systems Design Projects

A portfolio of independent, production-style projects on the routing and pricing stack of a ride-hailing platform: street-graph routing, driver repositioning, demand forecasting, price elasticity, and surge pricing.

Each project is its own GitHub repository with a reproducible pipeline, offline tests, an executed notebook with figures, and a README that states its data, method, and limitations. Shared map and graph helpers live in `routes-pricing-shared`, pinned by tag `v0.2.0`.

## System design overview

This is a conceptual ride-hailing architecture connecting the separate
projects; it is not an implemented end-to-end platform.

```mermaid
flowchart LR
    A["Trip requests and GPS observations"] --> B["Validate and map-match locations"]
    M["Street graph"] --> B
    B --> C["Routing and ETA estimates"]
    B --> D["Geohash demand forecasts"]
    D --> E["Driver repositioning recommendations"]
    C --> E
    D --> F["Capped and gated surge policy"]
    G["Price elasticity estimates"] --> F
    C --> H["Trip and price proposals"]
    F --> H
    H --> I["Trip outcomes and experiment assignments"]
    E --> I
    I --> J["Monitor service, pricing and forecast quality"]
    J --> D
```

The surge study uses a demand-history proxy rather than observed driver supply;
ETA, map matching and pricing experiments have the limitations noted below.

## Projects

| # | Name | Dataset | Main method | Repository |
|---|------|---------|-------------|-------------|
| 1 | Street Graph Routing | OpenStreetMap drive graph (Manhattan) | Dijkstra and A* with haversine heuristic, checked against `networkx` | [street-graph-routing-osmnx](https://github.com/Patotricks15/street-graph-routing-osmnx) |
| 2 | Driver Repositioning Recommender | PR01 forecast on the OSM graph | Top-demand geohash cells, shortest route to the nearest one | [driver-repositioning-recommender](https://github.com/Patotricks15/driver-repositioning-recommender) |
| 3 | Geohash Demand Forecast | Uber Pickups NYC (2014) | XGBoost with lag and POI features, `RandomizedSearchCV` | [geohash-demand-forecast-xgboost](https://github.com/Patotricks15/geohash-demand-forecast-xgboost) |
| 4 | Price Elasticity Log-Log | Uber & Lyft Cab Prices (Boston quotes) | Log-log regression with HC3 robust standard errors | [price-elasticity-loglog](https://github.com/Patotricks15/price-elasticity-loglog) |
| 5 | Surge Multiplier Heatmap | PR01 predictions | Capped, gated surge rule smoothed into a demand-weighted heatmap | [surge-multiplier-heatmap](https://github.com/Patotricks15/surge-multiplier-heatmap) |
| 6 | ETA Travel Time (LightGBM) | NYC taxi trips (`anandaramg/taxi-trip-data-nyc`, pending verification) | LightGBM regression on trip features, with a schema check before the run | [eta-travel-time-lgbm](https://github.com/Patotricks15/eta-travel-time-lgbm) |
| 7 | GPS Map Matching (HMM) | Recorded GPS trajectories (`taxi-trajectory`) with synthetic noise added | Hidden Markov Model map matching on an OSM graph | [gps-map-matching-hmm](https://github.com/Patotricks15/gps-map-matching-hmm) |
| 8 | Pricing A/B Test with CUPED | None yet: design only | CUPED-adjusted A/B test readout | [pricing-ab-test-cuped](https://github.com/Patotricks15/pricing-ab-test-cuped) |

## Not yet built / blocked

- **ETA Travel Time (LightGBM)** and **GPS Map Matching (HMM)**: the notebooks have not been run. The data source must be verified first (ETA) or attached in a Kaggle Notebook (GPS).
- **Pricing A/B Test with CUPED**: design only. No public dataset has arm assignment, so it needs real experiment logs.

## Key limitations

- Projects 3 and 5 use NYC data. Project 4 uses Boston quotes, not completed trips, and its elasticity is weakly identified.
- The data has no driver supply, so the surge multiplier uses a demand-history proxy.
- Driver positions in project 2 are simulated. The routing is real.

## Scope

This is part of an 8-repository plan. Projects are added here as they are completed; each repository listed above is self-contained and can be cloned, tested, and run independently.
