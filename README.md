# Project Title: Identifying Future Transit-Oriented Development Opportunities in San Francisco and Santa Clara Counties

# Group Number: 3

# Track B

# Our Website
https://joshuadsah.github.io/CP101_FP/

# Analysis
Our analysis can be run by running our code notebooks, located in the notebooks folder, from top to bottom.

# Obtaining Data
We obtained our data by downloading our data directly from the following data sources.

## Data Sources:
- California_Transit_Routes Shapefile: https://gis.data.ca.gov/datasets/dd7cb74665a14859a59b8c31d3bc5a3e_0/about (California State Geoportal)
- bay_area_counties_polygons Shapefile: https://opendata.mtc.ca.gov/datasets/MTC::san-francisco-bay-region-counties/about (MTC Open Data Catalog)
- tl_2026_06_bg Shapefiles: Block Groups: https://www.census.gov/cgi-bin/geo/shapefiles/index.php?year=2026&layergroup=Block+Groups (US Census Bureau)
- mtc_sb79_tod_zones.geojson: https://opendata.mtc.ca.gov/datasets/MTC::senate-bill-79-transit-oriented-development-zones/about (MTC Open Data Catalog)
- sf_parcels.geojson: https://data.sf.gov/Geographic-Locations-and-Boundaries/Map-of-Parcels-Active/5k2u-hdaw (DataSF | Open Data Portal)
- sf_future_resParcels.xlsx: https://housing.abag.ca.gov/data (MTC Bay Area Housing and Land Use Viewer)
- sc_parcels.geojson: https://data.sccgov.org/dataset/Parcels/h53q-4i8r (County of Santa Clara Open Data Portal)
- sc_future_resParcels.xlsx: https://housing.abag.ca.gov/data (MTC Bay Area Housing and Land Use Viewer)
- avg_transit_speeds_by_route_tod.csv: https://data.ca.gov/@caltrans/average-transit-speeds-by-route (California Open Data Portal)
- ACSDT5Y2024.B01003-Data.csv: https://data.census.gov/table/ACSDT5Y2024.B01003?q=Population+Total&g=050XX00US06075$1500000,06085$1500000 (US Census Bureau)
    - Filtered to block groups within San Francisco County and Santa Clara County for ACS 2024 5-Year Detailed Estimates for Table B01003
- cb_2023_us_county_500k shapefile: https://www2.census.gov/geo/tiger/GENZ2023/shp/cb_2023_us_county_500k.zip (US Census Bureau)

# Python Packages Used:
- geopandas
- pandas
- matplotlib
- contextily
- lonboard
- palettable
- numpy
- folium
- branca
- IPython
- seaborn
- re
- scipy
- mapclassify
