## 1. Determinação das coordenadas
Quando as coordenadas dos dados de origem estejam no formato de grelhas (e.g. atlas, inventários, etc), é necessário não apenas determinar as coordenadas geográficas requeridas pelo padrão Darwin Core, como preencher os restantes campos do padrão que dão ao utilizador dos dados toda a informação sobre  grelha de base, assim como a incerteza associada às coordenadas. Os campos Darwin Core que devem ser preenchidos, e a forma de os calcular é a seguinte:

| Termo DwC      | Cálculo |
| -------------- | ----------- |
| `decimalLatitude`      | determinar a coordenada do centroide de cada célula       |
| `decimalLongitude`   | determinar a coordenada do centroide de cada célula        |



## 2. Casos especiais
 