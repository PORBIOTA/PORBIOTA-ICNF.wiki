## Converter uma shapefile para csv em R

É possível fazer a conversão de uma **shapefile** para uma tabela **csv** em R usando o seguinte [script](https://github.com/PORBIOTA/PORBIOTA-ICNF/blob/main/Scripts_R/shp_to_csv).

Alternativamente, poderão usar este [script](https://github.com/PORBIOTA/PORBIOTA-ICNF/blob/main/Scripts_R/wkt_and_centroid_csv_from_shp.R) que para além de converter para **csv** extrai:
* os centroids no SRS original e em WGS84;
* A coordinatePrecision e a coordinateUncertaintyInMeters (apenas se o SRS original for em metros);
* As localidades para Portugal Continental e Ilhas da CAOP2020.

As instruções de utilização estão explicadas no início dos scripts.