# In Russian

Описание проекта

## Заметки

Реестр товаров (СТЕ -- стандартная товарная единица)
https://zakupki.mos.ru/sku/catalog

### От организаторов


Регламент Портала, база знаний и инструкции. 

https://zakupki.mos.ru/knowledgebase/main
https://zakupki.mos.ru/knowledgebase/article/regulation/cms

## Blazegraph

SPARQL-сервер:
+ webui: https://tender-hack-spb-manaslu.aa13q.ru/
+ endpoint: https://tender-hack-spb-manaslu.aa13q.ru/bigdata/sparql

python-либа: `pymantic` ([pip](https://pypi.org/project/pymantic/), [aur](https://aur.archlinux.org/packages/python-pymantic/))

пример запроса на python:

```python

from pymantic import sparql

server = sparql.SPARQLServer('https://tender-hack-spb-manaslu.aa13q.ru/bigdata/sparql')

# Loading data to Blazegraph
server.update('load <file:///tmp/data.ttl>')


# Executing query
result = server.query('select * where { ?s ?p ?o }')
for b in result['results']['bindings']:
    print(b['s']['value'], b['p']['value'], b['o']['value'])
```

[Пример данных для тестовой загрузки](https://raw.githubusercontent.com/dice-group/n3-collection/master/dataid.ttl)