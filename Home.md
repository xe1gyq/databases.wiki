Welcome to the databases wiki!

Filter

```sh
{$and: [{year: {$gt:2012}}, {year: {$lt: 2019}} ]}
{$and: [{year: {$gte:2012}}, {year: {$lte: 2019}} ]}
{$or: [{name:"Greg Powell"}, {name:"Mercedes Tyler"}, {name: "John Bishop"}]}
{name:"Intel"}
```

Project

```sh
{title: 1, year:1}
{name: 1, email_address:1, twitter_username: 1}
```

Sort

```sh
{year:-1}
{date:1}
{name}
```