# In Russian

Аннотация проекта.

В рамках проекта разработан составной алгоритм, позволяющий выполнять семантический поиск по товарам исходной таблицы. Выполнена нормализация и обогащение данных, развернута база знаний, реализовано исправление опечаток, поиск по леммам и семантически близких слов. Система доступна для взаимодействия по публичному REST API, код предоставлен на github.

## Презентация

+ [pdf](manaslu_at_tenderhack_spb.pdf)
+ [google slides](https://docs.google.com/presentation/d/18EQaocu2rmugvV64CA5XSdknimKnlm0LS5wX5eU3L8Y/edit?usp=sharing)

## Заметки

Реестр товаров (СТЕ -- стандартная товарная единица)
https://zakupki.mos.ru/sku/catalog

### От организаторов


Регламент Портала, база знаний и инструкции. 

https://zakupki.mos.ru/knowledgebase/main
https://zakupki.mos.ru/knowledgebase/article/regulation/cms

## Blazegraph

SPARQL-сервер [уже выключен]:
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
