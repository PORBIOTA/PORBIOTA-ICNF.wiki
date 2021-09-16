## 1. Determinação das coordenadas
Quando as coordenadas dos dados de origem estão no formato de grelhas (e.g. atlas, inventários, etc), é necessário determinar as coordenadas geográficas requeridas pelo padrão Darwin Core, bem como preencher os restantes campos do padrão que dão ao utilizador dos dados toda a informação sobre a grelha de base e também a incerteza associada às coordenadas. Os campos Darwin Core que devem ser preenchidos, e a forma de os calcular é a seguinte (por ordem de cálculo):

### 1.1. Termos a calcular no SRS original do shapefile

| Termo DwC      | Cálculo |
| -------------- | ----------- |
| `footprintWKT`      | representação no formato Well Known Text dos limites da célula       |
| `footprintSRS`     | sistema de referência usado para a representação Well Known Text dos limites da célula       |
| `verbatimLatitude`     | determinar a coordenada do centro de cada célula (_real centroid_*)    |
| `verbatimLongitude`     | determinar a coordenada do centro de cada célula (_real centroid_*)     |
| `verbatimSRS`     | sistema de referência usado nas coordenadas verbatim       |
| `coordinateUncertaintyInMeters `   | determinar a distância em metros entre a coordenada do centro da quadrícula e o ponto mais distante da célula (normalmente será igual a metada da diagonal da célula, que pode ser determinada aplicando o teorema de  Pitágoras)** |

***Nota 1**: Os centroides devem sobrepor-se exatamente à linha/polígono e obtidos por ferramenta (ex: RealCentroid – plugin no QGIS).

****Nota 2**: O termo `coordinateUncertaintyInMeters ` deve ser calculado numa projeção em metros. Como habitualmente os dados do ICNF vêm em SRS tais como EPSG 3763 ou EPSG 23029 (que são originalmente em metros) este parâmetro está agrupado àqueles que devem ser calculados no SRS original.

### 1.2. Termos a calcular em WGS84

| Termo DwC      | Cálculo |
| -------------- | ----------- |
| `decimalLatitude`      | determinar a coordenada do centro de cada célula/converter `verbatimLatitude` para WGS84     |
| `decimalLongitude`     | determinar a coordenada do centro de cada célula/converter `verbatimLongitude` para WGS84      |
| `geodeticDatum`        | colocar o datum do SRS (neste caso é WGS84)    |
| `coordinatePrecision `      | precisão da coordenada      |

### 1.3. Outros campos
Se necessário, cruzar os centróides com a shapefile "CAOP" (utilizar sempre os SRS originais) para obter os nomes das localidades.
Existem outros campos Darwin Core que podem ser incluídos. Pode-se consultar, para isso, a página de referência do [Darwin Core](https://dwc.tdwg.org/terms/#location) para a classe `Location`


## 2. Casos especiais

(_Em discussão, presentemente não se aplica_)

Quando a célula se situa junto à fronteira ou linha de costa, é possível que o centro da célula se situe fora dos limites do território (em Espanha ou no mar). Nestes casos, deve intersectar primeiro a célula com os limites de Portugal, e só depois determinar o centro da célula. Garante-se, assim, que as coordenadas estão dentro dos limites do território. No caso das Ilhas deve permanecer o ponto centróide da quadrícula, mesmo que fique no mar.

## 3. Notas finais
Antes de se prosseguir com o trabalho, deve ser feita a sobreposição do shapefile original com o csv e verificar se há desvios nas coordenadas e atributos ou discrepâncias várias.
Sempre que há desvios nas grelhas, outliers ou dados estranhos (atributos ou localizações) deve ser tirada a dúvida com o coordenador do projeto ou ICNF.
O SRS original deve ser mencionado nos metadados, bem como a descrição de todas as decisões tomadas.