# MongoDB Compass

## Session 01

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

#### First

```sh
{$and: [{number_of_employees: {$gte:50}}, {number_of_employees: {$lte: 1000}} ]}
{name: 1, number_of_employees: 1}
{number_of_employees: 1}
```

#### Second

```sh
{$and: [{founded_year: 2008}, {founded_month: 10} ]}
{name: 1, founded_year: 1, founded_month: 1}
{Created_at: 1}
```

## Session 02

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

### Exercises

#### First

```sh
{house_rules: /no part.*/i}
{house_rules: /banned party/i}
{$or: [{house_rules: /no par.*/i}, {house_rules: /no fiest.*/i}, {house_rules: /no pet.*/i}]}
{$and: [{house_rules: /no par.*/i}, {house_rules: /no pet.*/i}]}
```