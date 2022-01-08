# MongoDB PyMongo

```sh
>>> import pymongo
>>> from pymongo import MongoClient
>>> client = MongoClient()
>>> client = MongoClient('mongodb+srv://...&appname=MongoDB%20Compass&ssl=true', 27017)
>>> collection = db['sample_mflix']
>>> db.list_collection_names()
[u'users', u'comments', u'movies', u'theaters', u'sessions']
```