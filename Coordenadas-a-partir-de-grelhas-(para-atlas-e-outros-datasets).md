## 1. Determinação das coordenadas
Quando as coordenadas dos dados de origem estejam no formato de grelhas (e.g. atlas, inventários, etc), é necessário não apenas determinar as coordenadas geográficas requeridas pelo padrão Darwin Core, como preencher os restantes campos do padrão que dão ao utilizador dos dados toda a informação sobre  grelha de base, assim como a incerteza associada às coordenadas. Os campos Darwin Core que devem ser preenchidos, e a forma de os calcular é a seguinte:

| Termo DwC      | Cálculo |
| -------------- | ----------- |
| `decimalLatitude`      | determinar a coordenada do centro de cada célula, normalmente no SRS WGS84       |
| `decimalLongitude`     | determinar a coordenada do centro de cada célula, normalmente no SRS WGS84       |
| `verbatimLongitude`     | determinar a coordenada do centro de cada célula, no SRS original do shapefile        |
| `verbatimLatitudee`     | determinar a coordenada do centro de cada célula, no SRS original do shapefile       |
| `verbatimSRS`     | sistema de referência usado nas coordenadas verbatim       |
| `geodeticDatum`        | colocar o datum do SRS (normalmente será WGS84     |
| `coordinateUncertaintyInMeters `   | determinar a distância em metros entre a coordenada do centro da quadrícula e o ponto mais distante da célula. Normalmente será igual a metada da diagonal da célula, que pode ser determinada aplicando o teorema de  Pitágoras |
| `coordinatePrecision `      | precisão da coordenada       |
| `footprintWKT `     | representação no formato Well Known Text dos limites da célula, no SRS original do shapefile     |
| `footprintSRS `        | sistema de referência usado para a representação Well Known Text dos limites da célula

Existem outros campos Darwin Core que podem ser incluídos. Pode-se consultar, para isso, a página de referência do [Darwin Core](https://dwc.tdwg.org/terms/#location) para a classe `Location`


## 2. Casos especiais

(Em discussão, presentemente não se aplica)
Quando a célula se situe junto à fronteira ou linha de costa, é possível que o centro da célula se situe fora dos limites do território (em Espanha ou no mar). Nestes casos, deve intersectar primeiro a célula com os limites de Portugal, e só depois determinar o centro da célula. Garante-se, assim, que as coordenadas estão dentro dos limites do território. 

 