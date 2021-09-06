A conversão para as colunas Darwin Core dos resultados obtidos pelo locationExtractor de Espanha deverá ser a seguinte:

| Termo DwC      | Colunas Location Extractor|
| -------------- | ----------- |
| stateProvince | state|
| county | county/province (não existem em simultâneo)|
| muncipality |  municipality, se não houver, city, se não houver, town, se não houver, village |
| locality | hamlet,se não houver, borough, se não houver, village, se não houver, town, se não houver, city |

No OpenRefine pode-se usar o seguinte código que poderão aplicar directamente nas colunas Darwin Core, mesmo já estando preenchidas com os resultados do CAOP de Portugal. Tenham em atenção o municipality2 e o county2, adaptem consoante esteja a vossa tabela. Ambos esses deverão apontar para a coluna que veio do Location Extractor.

**stateProvince**
if(value==null,
	cells["state"].value,
value)

**county**
if(value==null,
	if(cells["county2"].value == null,
		cells["province"].value,
	cells["county2"].value),
value)


**municipality**
if(value==null,
	if(cells["municipality2"].value == null,
		if(cells["city"].value==null,
			if(cells["town"].value==null,
				cells["village"].value,
			cells["town"].value),
		cells["city"].value),
	cells["municipality2"].value),
value)


**locality**
if(value==null,
	if(cells["hamlet"].value == null,
		if(cells["borough"].value==null,
			if(cells["village"].value==null,
				if(cells["town"].value==null,
					cells["city"].value,
				cells["town"].value),
			cells["village"].value),
		cells["borough"].value),
	cells["hamlet"].value),
value)
