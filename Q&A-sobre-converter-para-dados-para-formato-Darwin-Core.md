A conversão de um conjunto de dados para o formato padrão Darwin Core não é um processo simples, por estar muitas vezes sujeito ao formato inicial dos dados, e por vezes à interpretação que se faça do próprio padrão, o que por sua vez tem sempre algum nível de subjectividade. 

Nesta página enlenca-se as questões levantadas relativamente à codificação dos dados no formato DwC e a solução adoptada, que servirá de referência futura.

## 1. Como codificar a data em `eventDate`, quando na informação na fonte não for possível determinar uma data concreta, mas apenas um intervalo de datas?

Para colocar um intervalo de datas que define o período no qual ocorreu o evento de observação, estas podem ser codificadas na seguinte forma (exemplos):
- `2010-01-01/2010-03-31`, no caso do evento ter ocorrido no primeiro trimestre de 2010
- `2010-01/2010-03`, o que é equivalente ao anterior, mas com a notificação apenas ao nível do mês
- `2010/2012`, para um projecto que decorreu entre 2010 e 2012.

## 2. Como organizar um dataset em que é incluída informação sobre a relação entre espécies?

Quando os dados incluem informação sobre a relação entre espécies (p.e. parasita/hospedeiro, predador/presa, forófito, polinizador/planta polinizada, etc), é possível preparar um dataaset que documente ambos os taxa que fazem parte da relação, e o tipo de relação. Neste caso, é necessário recorrer à extensão do Darwin Core `resourceRelationship` (https://tools.gbif.org/dwca-validator/extension.do?id=dwc:ResourceRelationship). Esta pode ser associada a um core `Event`, à qual será também associada a tabela `Occurrence` com as ocorrências dos taxa que fazem parte da relação. Na tabela `resourceRelationship` pode documentar o tipo de relação, por exemplo, entre a ocorrência do animal e a ocorrência do parasita, e que usa os respectivos occurrenceID. Vejam o seguinte exemplo: https://github.com/tdwg/dwc-qa/issues/140

## 3. Se um dataset incluir vários métodos de identificação das espécies, e isso causar duplicação de ocorrências, devo incluir todas as identificações?

Imaginando, por exemplo, um dataset de morcegos, em que existem 2 tipos de “identificações” possíveis, acústica e morfologia. Devo incluir ambas as ocorrências, determinadas pelos dois métodos, mesmo que isso possa causar duplicação?

Sim, devem ser incluídas ambas as ocorrências. A razão para fazer a duplicação pode ser a seguinte: imagine-se que há um investigador que está a fazer um estudo das ocorrências de morcego com base nas identificações por som! Se não colocarmos estas ocorrências, por serem duplicados de outras, estamos a remover dados que podem ser importantes para esse estudo...