# MongoDB Compass

## Session 06

> Cuántos Pokémon hay por cada type_1

```sh
$group
{
  _id: "$type_1",
  count: {
    $sum: 1
  }
}

$sort
{
  count: -1
}

$match
{
  _id: "Grass"
}
```

> Cuáles pokemon tienen una "z" en su nombre en inglés

```sh
{
  en_name: {$in: [/z/i]}
}
```

> Cuántos pokemon tienen una "z" en su nombre en francés

```sh
$match
{
  fr_name: {$in: [/z/i]}
}

$group
{
  _id: "$fr_name",
  count: {
    $sum: 1
  }
}

$count
'count'
```

```sh
$match
{
  fr_name: {$in: [/z/i]}
}

$project
{
  type_2: 1,
  fr_name: 1,
}

$count
'fr_name'
```

> El curso más caro de Canva

```sh
$match
{
  title: {$in: [/canva/i]}
}

$sort
{
  price: 1
}
```

> El promedio de suscriptores de los que son de paga

```sh
$match
{$or: [{"Is Paid":"True"}, {"Is Paid":"Yes"}, {isPaid: "True"}, {isPaid: "Yes"}]}

$addFields
{
  numSubscribers_int: { $toInt: "$numSubscribers" }
}

$group
{
  _id: null,
  average_users: {
    $avg: "$numSubscribers_int"
  }
}
```

> Cuando reviews hay por año

```sh
$group
{
  _id: {$year: "$publishedTime"},
  reviews: {
    $sum: "$numReviews"
  }
}
```

## Session 05

> - https://stackoverflow.com/questions/406230/regular-expression-to-match-a-line-that-doesnt-contain-a-word

```sh
$match
{
  Country: {$in: [/^((?!Grand Total).)*$/]}
}

$sort
{
  Deaths: 1,
  "Update Time": -1
}

$sort
{
  Cases: 1,
  "Update Time": -1
}

$group
{
  _id: null,
  average_cases: {
    $avg: "$Cases"
  },
  average_deaths: {
    $avg: "$Deaths"
  }
}

$limit
5
```

## Session 04

### 01

```sh
{ promedio: {$avg: calificacion} }
```

```sh
$match
{
  property_type: "House",
  bedrooms: {$gte: 1}
}

$addFields
{
  pricebedroom: {$divide:["$price","$bedrooms"]}
}

$group
{
  _id: null,
  posts: {
    $sum: 1
  },
  sumpricebedroom: {$sum: "$pricebedroom"}
}

$addFields
{
  avg_price_bedroom: {$divide: ["$sumpricebedroom", "$posts"]}
}
```

### 02

```sh
$match
{
  property_type: "House",
  bedrooms: {$gte: 1}
}

$addFields
{
  pricebedroom: {$divide:["$price","$bedrooms"]}
}

$group
{
  _id: {$year: "$first_review"},
  posts: {
    $sum: 1
  },
  sumpricebedroom: {$sum: "$pricebedroom"},
  maxprice: {$max: "$pricebedroom"},
  minprice: {$min: "$pricebedroom"}
}

$addFields
{
  avg_price_bedroom: {$divide: ["$sumpricebedroom", "$posts"]}
}

$sort
{
  _id: -1
}
```

### 03

> Costo promedio por cama de las publicaciones por pais

```sh
$match
{
  property_type: "House",
  beds: {$gte: 1}
}

$addFields
{
  pricebeds: {$divide:["$price","$beds"]}
}

$group
{
  _id: "$address.country_code",
  posts: {
    $sum: 1
  },
  sumpricebeds: {$sum: "$pricebeds"}
}

$addFields
{
  avg_price_beds: {$divide: ["$sumpricebeds", "$posts"]}
}

$sort
{
  _id: -1
}
```

### 04

> Cuantas peliculas hay por anio...

```sh
$group
{
  _id: "$year",
  movies_per_year: {
    $sum: 1
  },
}

$sort
{
  _id: -1
}

$match
{
  movies_per_year: {$gte: 10}
}

$match
{
  _id: 1975
}
```

### 05

> Bedu Session 04 Lookup 01

@ Comments

```sh
$lookup
{
  from: 'movies',
  localField: 'movie_id',
  foreignField: '_id',
  as: 'commented_movie'
}

$addFields
{
  selected_movie: {$arrayElemAt: ["$commented_movie", 0]}
}

$addFields
{
  movie_title: "$selected_movie.title"
}

$project
{
  name: 1,
  "selected_movie.title": 1,
  movie_title: 1
}
```

### 06

> De la coleccion comments agregar la contrasena de la coleccion users. 
> Todos los creditos a @Carlos Guillermo

```sh
$lookup
{
  from: 'users',
  localField: 'name',
  foreignField: 'name',
  as: 'this_user'
}

$addFields
{
  selected_user: {$arrayElemAt: ["$this_user", 0]}
}

$addFields
{
  this_user_password: "$selected_user.password"
}
```

### 07

2 pipelines:

- listingsAndReviews
- listingsAndReviewsXe1gyq

@ listingsAndReviews

```sh
$addFields
{
  year: {$year: "$first_review"}
}

$lookup
{
  from: 'listingsAndReviewsXe1gyq',
  localField: 'year',
  foreignField: '_id',
  as: 'per_year'
}
```
### 08

> Crear una vista (nueva coleccion) desde un pipeline que ya tengan guardado en mflix o airbnb. 


## Session 03

### Filter

```sh
{transit: /metro/} # Exact match
{transit: /metro/i} # Insensitive
{email: /^m/} # Starts with m
{email: /@cats.com$/} # Ends with cats.com
{email: /on.es$/}
{name: /.*y/i} # Any match before
{name: /.*y.*/i} # Any match before and after
```

```sh
{$or: [{"address.country_code": /ca.*/i}, {"address.country_code": /mx*/i}]}
{$or: [{"address.country_code": /mx/}, {"address.location.type": /point/}]}
{amenities: {$in: ['Kitchen']}}
{amenities: {$in: ["Kitchen","Wifi","Elevator"]}}
{amenities: {$in: ["Kitchen","Wifi",{$regex}]}}
{amenities: /elevator/i}
```

```sh
{price: {$lte: 100}, "address.country_code": "ES"}
{price: {$lte: 100}, "address.country_code": "ES", "review_scores.review_scores_rating": {$gte: 80}, amenities: {$in: ["Internet","Wifi"]}}
{price: {$lte: 100}, "address.country_code": "ES", "review_scores.review_scores_rating": {$gte: 80}, amenities: {$in: ["Internet","Wifi"]}, amenities: {$in: ["Heating"]}}
{price: {$lte: 100}, "address.country_code": "ES", "review_scores.review_scores_rating": {$gte: 80}, amenities: {$in: ["Internet","Wifi"]}, amenities: {$in: ["Heating"]}, amenities: {$in: ["Pool"]}}
{price: {$lte: 100}, "address.country_code": "ES", "review_scores.review_scores_rating": {$gte: 80}, amenities: {$in: ["Internet","Wifi"]}, amenities: {$in: ["Heating", "Pool"]}}
```

```sh
{price: 1, address: 1}
{price: 1, address: 1, review_scores: 1, amenities: 1}
```

```sh
{$or: [{price: {$lte: 100}, "address.country_code": "ES", "review_scores.review_scores_rating": {$gte: 80}, amenities: {$in: ["Internet","Wifi"]}, amenities: {$in: ["Heating", "Pool"]}}]}
```

```sh
{$and: [{$or: [{price: {$lte: 100}, "address.country_code": "ES", "review_scores.review_scores_rating": {$gte: 80}, amenities: {$in: ["Internet","Wifi"]}, amenities: {$in: ["Heating", "Pool"]}}]}, {$or: [{price: {$lte: 100}, "address.country_code": "ES", "review_scores.review_scores_rating": {$gte: 80}, amenities: {$in: ["Internet","Wifi"]}, amenities: {$in: ["Heating", "Pool"]}}]}]}
```

### Aggregations

$addField

```sh
{
  airbnb_amenities: {$size: "$amenities"}
}

{
  airbnb_amenities: {$size: "$amenities"},
  airbnd_reviews: {$size: "$reviews"}
}
```

$projects

```sh
{
  name: 1
}
```

$sort

```sh
{
  airbnb_amenities: -1
}

{
  airbnd_reviews: -1,
}
```

### Exercises

#### 01

```sh
{house_rules: /no part.*/i}
{house_rules: /banned party/i}
{$or: [{house_rules: /no par.*/i}, {house_rules: /no fiest.*/i}, {house_rules: /no pet.*/i}]}
{$and: [{house_rules: /no par.*/i}, {house_rules: /no pet.*/i}]}
```

#### 02

> LocacionesdeAirbnb que sean mayores que 100 y menores 130, no se permita fumar, tenga elevador y plancha y que este en mexico 

```sh
{$and: [{price: {$gte: 100}}, {price: {$lte: 160}}]}
{house_rules: /no smoke/}
{amenities: {$in: ["Elevator", "Iron"]}}
{"address.country_code": "CA"}

{$and: [{price:{$gt:100}},{price:{$lt:130}},{house_rules:/no smoking/i},{amenities:{$in:["Elevator"]}},{amenities:{$in:["Iron"]}},{"address.country_code":"CA"}]}

{$and:[{price: {$gte: 100, $lte: 130}},{house_rules: /smoke.*/i},{amenities:{$in:["iron","Elevator"]}},{"address.country_code": "CA"} ]} 
```

```sh
{$or: [{$and: [{price: {$gte: 100}}, {price: {$lte: 160}}]}, {house_rules: /no smoke/}, {amenities: {$in: ["Elevator", "Iron"]}}, {"address.country_code": "CA"}]}
```

#### 03

> Publicaciones de Airbnb que tienen Wifi o Internet y el numero de reviews acomodados descendiente 

$addFields

```sh
{
  airbnb_reviews: {$size: "$reviews"}
}
```

$match
```sh
{
  amenities: {$in:["Wifi","Internet"]}
}
```

$sort

```sh
{
  airbnb_reviews: -1
}
```

$project

```sh
{
  name: 1,
  airbnb_reviews: 1
}
```

```sh
# Requires the PyMongo package.
# https://api.mongodb.com/python/current

client = MongoClient('mongodb+srv://xe1gyq:iamxe1gyq@cluster0.zkcb3.mongodb.net/test?authSource=admin&replicaSet=atlas-i8zs8f-shard-0&readPreference=primary&appname=MongoDB+Compass&ssl=true')
result = client['sample_airbnb']['listingsAndReviews'].aggregate([
    {
        '$addFields': {
            'airbnb_reviews': {
                '$size': '$reviews'
            }
        }
    }, {
        '$match': {
            'airbnb_reviews': {
                '$lte': 5
            }, 
            'address.country_code': 'US', 
            'amenities': {
                '$in': [
                    'Pool'
                ]
            }
        }
    }, {
        '$limit': 10
    }, {
        '$sort': {
            'airbnb_reviews': 1
        }
    }, {
        '$project': {
            'name': 1, 
            'airbnb_reviews': 1
        }
    }
])
```

## Session 02

> Basic Queries

### Filters

```sh
{$and: [{year: {$gt:2012}}, {year: {$lt: 2019}} ]}
{$and: [{year: {$gte:2012}}, {year: {$lte: 2019}} ]}
{$or: [{name:"Greg Powell"}, {name:"Mercedes Tyler"}, {name: "John Bishop"}]}
{name:"Intel"}
{$or: [{class_id: {$eq:357}}, {class_id: {$eq: 57}} ]}
{$or: [{class_id: 357}, {class_id: 57} ]}
{$and: [{number_of_employees: {$gte:50}}, {number_of_employees: {$lte: 1000}} ]}
```

### Projects

```sh
{title: 1, year:1}
{name: 1, email_address:1, twitter_username: 1}
{_id: 1, class_id:1}
```

### Sorts

```sh
{year:-1}
{date:1}
{name}
{class_id: -1}
```

### Exercises

#### 01

```sh
{$and: [{number_of_employees: {$gte:50}}, {number_of_employees: {$lte: 1000}} ]}
{name: 1, number_of_employees: 1}
{number_of_employees: 1}
```

#### 02

```sh
{$and: [{founded_year: 2008}, {founded_month: 10} ]}
{name: 1, founded_year: 1, founded_month: 1}
{Created_at: 1}
```