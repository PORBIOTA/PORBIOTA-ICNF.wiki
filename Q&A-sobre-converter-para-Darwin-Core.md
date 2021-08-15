A conversão de um conjunto de dados para o formato padrão Darwin Core não é um processo simples, por estar muitas vezes sujeito ao formato inicial dos dados, e por vezes à interpretação que se faça do próprio padrão, o que por sua vez tem sempre algum nível de subjectividade. 

Nesta página enlenca-se as questões levantadas relativamente à codificação dos dados no formato DwC e a solução adoptada, que servirá de referência futura.

## 1. Como codificar a data em `eventDate`, quando na informação na fonte não for possível determinar uma data concreta, mas apenas um intervalo de datas?

Para colocar um intervalo de datas que define o período no qual ocorreu o evento de observação, estas podem ser codificadas na seguinte forma (exemplos):
- `2010-01-01/2010-03-31`, no caso do evento ter ocorrido no primeiro trimestre de 2010
- `2010-01/2010-03`, o que é equivalente ao anterior, mas com a notificação apenas ao nível do mês
- `2010/2012`, para um projecto que decorreu entre 2010 e 2012.