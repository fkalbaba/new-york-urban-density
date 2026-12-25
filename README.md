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
