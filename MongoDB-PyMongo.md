# MongoDB PyMongo

## Connection

```sh
>>> import pymongo
>>> from pymongo import MongoClient
>>> client = MongoClient()
>>> client = MongoClient('mongodb+srv://...&appname=MongoDB%20Compass&ssl=true', 27017)
```

## Queries

```sh
>>> collection = db['sample_mflix']
>>> db.list_collection_names()
[u'users', u'comments', u'movies', u'theaters', u'sessions']
```

```sh
>>> database_name = 'sample_mflix'
>>> database = db[database_name]
>>> collection = db.collection_names(include_system_collections=False)
>>> for collect in collection:
...     print collect
... 
users
comments
movies
theaters
sessions
```