## 1. Determinação das coordenadas
Quando as coordenadas dos dados de origem estejam no formato de grelhas (e.g. atlas, inventários, etc), é necessário não apenas determinar as coordenadas geográficas requeridas pelo padrão Darwin Core, como preencher os restantes campos do padrão que dão ao utilizador dos dados toda a informação sobre  grelha de base, assim como a incerteza associada às coordenadas. Os campos Darwin Core que devem ser preenchidos, e a forma de os calcular é a seguinte:

| Termo DwC      | Cálculo |
| -------------- | ----------- |
| `decimalLatitude`      | determinar a coordenada do centro de cada célula, normalmente no SRS WGS84       |
| `decimalLongitude`     | determinar a coordenada do centro de cada célula, normalmente no SRS WGS84       |
| `geodeticDatum`        | colocar o datum do SRS (normalmente será WGS84     |
| `coordinateUncertaintyInMeters `   | determinar a distância em metros entre a coordenada do centro da quadrícula e o ponto mais distante da célula. Normalmente será igual à diagonal da célula, que pode ser determinada aplicando o teorema de  Pitágoras |
| `decimalLatitude`      | determinar a coordenada do centro de cada célula, normalmente no SRS WGS84       |
| `decimalLongitude`     | determinar a coordenada do centro de cada célula, normalmente no SRS WGS84       |
| `geodeticDatum`        | colocar o datum do SRS (normalmente será WGS84     |


## 2. Casos especiais
 