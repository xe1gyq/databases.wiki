# MongoDB Jupyter Notebook

> https://jupyter.org/try

```sh
!!/srv/conda/envs/notebook/bin/python -m pip install "pymongo[srv]"
!!python3 -m pip install pymongo[srv]
!!pip install pymongo[srv]
!!python -m pip install pymongo[srv] odo
```

```sh
import pandas as pd
import pymongo
from pymongo import MongoClient
```

```sh
client = MongoClient('mongodb+srv://xe1gyq:iamxe1gyq@cluster0.zkcb3.mongodb.net/test?authSource=admin&replicaSet=atlas-i8zs8f-shard-0&readPreference=primary&appname=MongoDB%20Compass&ssl=true')
```

```sh
db = client.sample_mflix
collection = db.movies
data = pd.DataFrame(list(collection.find()))
```

```sh
data
```