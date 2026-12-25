# New York City: Population Density and Access to Urban Services

This project examines how population density relates to access to everyday urban services across New York City's residential neighbourhoods.

## Research questions

1. How is the population distributed across residential neighbourhoods, and where is density highest?
2. How many public services (schools, libraries, parks, health sites and fire stations) are available in each neighbourhood, and how does that compare with its population?
3. How far do residents live from the nearest service of each type?
4. Do denser neighbourhoods have better access to services, or do the services themselves cluster elsewhere?
5. Can neighbourhoods be grouped by their density and service profiles?

## Data sources

| File | Description | Source |
|---|---|---|
| `raw-data/nyc_nta_2020.geojson` | 2020 Neighbourhood Tabulation Area (NTA) boundaries, 262 polygons | NYC Open Data, dataset `9nt8-h7nd` |
| `raw-data/nyc_facilities.csv` | Facilities Database (FacDB), 34,446 records with type, name and coordinates | NYC Open Data, dataset `ji82-xba5` |
| `raw-data/nyc_tract_population_2020.json` | 2020 Census population by census tract (2,327 tracts; total 8,804,190) | U.S. Census Bureau, TIGERweb layer 6 |
| `raw-data/nyc_tract_to_nta.csv` | Lookup table that assigns each census tract to an NTA | NYC Open Data, dataset `hm78-6dwm` |

The raw files are kept unchanged in `raw-data/`. All cleaning happens in `notebook/01_cleaning.ipynb`, which writes the results to `clean-data/`.

## Cleaning decisions

- **Residential neighbourhoods only:** the analysis keeps the 197 NTAs with `ntatype = 0`. The other 65 NTAs are parks, cemeteries, airports and similar non-residential areas.
- **Population:** tract populations are assigned to NTAs with the lookup table. All 2,327 tracts matched an NTA.
- **Health facilities:** mobile units, school-based clinics, enriched housing and residential structures are removed, because they do not represent a fixed place where residents go for care. This leaves 899 health sites after duplicates are removed.
- **Invalid coordinates:** 679 facilities recorded at latitude 0 and longitude 0 are removed.
- **Duplicates:** records that share a service type and a location (rounded to four decimals) are treated as duplicates and removed, except for schools, where several school records can share a building.
- **Missing neighbourhoods:** seven facilities with no NTA code are assigned to the nearest neighbourhood. All of them are within 53 metres of their neighbourhood.
- **Non-service record:** one NYCHA community centre record that was labelled as a school is removed.

The final dataset contains 3,310 services: 1,520 schools, 899 health sites, 450 parks, 222 libraries and 219 fire stations.

## Methods

1. **Density:** population divided by land area in square kilometres, using the NTA `shape_area` field converted to km².
2. **Service supply:** the number of each service type in each neighbourhood, and the number per 10,000 residents.
3. **Distance to services:** for each census tract, the straight-line distance (in metres, using the UTM 18N projection) to the nearest service of each type. Tract distances are then averaged for each neighbourhood, weighted by population. The share of residents living within 800 metres of a service is also reported.
4. **Correlation:** Spearman rank correlation between density, service counts and distances, because the relationships are not linear.
5. **Clustering:** K-Means on log-transformed density, services per 10,000 residents and distance, scaled before clustering. The number of clusters was chosen with silhouette scores for k = 2 to 7; k = 3 was chosen because it is easier to interpret.
6. **Screening:** neighbourhoods that fall in the least-served quarter and the farthest quarter for a service are flagged. Flags are relative to the rest of the city.

## How to run

Requirements: Python 3.14 (or a recent Python 3 version) and the packages in `requirements.txt`.

```bash
python -m venv .venv
.venv\Scripts\activate          # on Windows
pip install -r requirements.txt
```

Then run the notebooks in this order:

1. `notebook/01_cleaning.ipynb`: reads the files in `raw-data/`, cleans them and writes `clean-data/`.
2. `notebook/02_analysis.ipynb`: reads `clean-data/`, runs the analysis and saves the charts to `figures/`.

Both notebooks use relative paths, so they must be run from inside the `notebook/` folder or opened in VS Code with the workspace root set to this project.

## Key findings

- **Density varies widely:** the median neighbourhood has about 16,600 residents per km², and the densest, Upper East Side-Yorkville, has about 66,300. Manhattan's average density is roughly nine times that of Staten Island.
- **Most residents live close to services:** 71.8% of residents live within 800 metres of a library, and the shares for schools (96.7%), parks (74.4%), health sites (83.2%) and fire stations (66.9%) are also high.
- **Density and distance are strongly linked:** neighbourhoods with higher density have shorter average distances to services (Spearman ρ = −0.78). The link between density and the number of services per resident is very weak (ρ = 0.05), which suggests services are spread in proportion to population rather than concentrated where people are densest.
- **Three neighbourhood types:** K-Means separates the neighbourhoods into three groups: dense and well supplied (76 neighbourhoods, about 3.3 million residents), low-density and distant from services (50 neighbourhoods, about 1.7 million), and dense with low supply (71 neighbourhoods, about 3.8 million).
- **Screening:** five neighbourhoods have three or more flags: two in Queens, one in Brooklyn and two in Staten Island. All of them have below-median density.
- **Low counts do not mean low need:** Stuyvesant Town-Peter Cooper Village has about 22,500 residents and no services within its boundary, yet its residents live about 356 metres from the nearest school and 362 metres from the nearest park on average. The flags measure supply and distance, not deprivation.

## Figures

![Population density across residential neighbourhoods](figures/01_density_histogram.png)
*Distribution of population density across the 197 residential neighbourhoods.*

![Density map](figures/02_density_map.png)
*Neighbourhoods grouped into five density classes by quintile.*

![Density by borough](figures/03_density_by_borough.png)
*Density distribution within each borough.*

![Services by borough](figures/04_services_by_borough.png)
*Number of services of each type in each borough.*

![Correlation heatmap](figures/05_correlation.png)
*Spearman correlations between density, service counts and distances.*

![Screening map](figures/06_screening_map.png)
*Neighbourhoods coloured by number of service flags; the five with three or more flags are labelled.*

![Neighbourhood types](figures/07_neighbourhood_types.png)
*Three neighbourhood types from K-Means clustering.*


## Limitations

- **Straight-line distance:** distances are measured as the crow flies, not by road, transit or walking time.
- **No quality or capacity:** the analysis counts facilities but does not measure their size, quality, opening hours or waiting times.
- **Parks are points:** each park is treated as one location, so large parks are not measured by their area or entrances.
- **Census 2020:** population figures are from 2020 and do not reflect later changes.
- **Relative flags:** flags compare neighbourhoods with each other and do not show absolute shortages.
- **Overlapping clusters:** silhouette scores are around 0.35, so cluster boundaries are approximate.
