Goq is a SQL-based DB access library. This section describes the basic usage of Goq.

Goq consists of two parts: query builder and result mapper. You can use only query  builder for query construction, or use both for easy result mapping.

## Installation

```go
go get -u github.com/ryym/goq/...
```

## Hello, World

To try just a query building, no DB setup is required.

```go
package main

import (
	"fmt"

	"github.com/ryym/goq"
	"github.com/ryym/goq/dialect"
)

func main() {
	z := goq.NewBuilder(dialect.Generic())

	cities := z.Table("cities")
	id := z.Col("cities", "id")
	q := z.Select(id).From(cities).Where(id.Eq(1))

	fmt.Println(q.Construct())
	// Output: SELECT cities.id FROM cities WHERE cities.id = ? [1] <nil>
}
```

> The name `z` has no special meaning here. We often use this character for Goq's query builder to avoid duplication with other common one-character variables.

Of course, it is inconvenient to need to define a table name and column name every time. To avoid this, let's generate your custom query builder.

## Generate Custom Builder

A custom query builder is a struct which embeds the Goq's query builder and auto-generated _table helpers_ from your model structs. This helps you write queries using your application's tables with readability and basic type safety.

To generate your custom builder, first you need to define your models mapped to your DB tables. Goq generate a custom builder from them by [go generate](https://blog.golang.org/generate).

```go
package main

// First, define your models.
type Country struct {
	ID   int
	Name string
}

type City struct {
	ID        int
	Name      string
	CountryID int
}

// Next, define `Tables` struct which lists the tables you want to
// generate a builder for. This struct is never used actually.
// It exists just for code generation.
type Tables struct {
	// Field name: Table name
	// Field type: Model
	countries Country
	cities    City
}

// And don't forget this line!
//go:generate goq
```

```bash
# Run this to generate the custom builder.
$ go generate
```

> Currently, a model struct cannot have columns in its embedded structs.

> See [Query Builder Generation](https://github.com/ryym/goq/wiki/Query-Builder-Generation) for more details.

The above command will create `goq.go` file in the current directory. This source file contains definitions of some table helpers like `Countries` or `Cities`. Using them, now you can write a query more easily.

```go
func main() {
	// Use generated `NewBuilder` instead of `goq.NewBuilder`.
	z := NewBuilder(dialect.Generic())

	q := z.Select(z.Cities.All()).From(z.Cities).Where(z.Cities.ID.Eq(1))

	fmt.Println(q.Construct())
	// Output: SELECT cities.id, cities.name, cities.country_id FROM cities WHERE cities.id = ? [1] <nil>
}
```

That's it. Once you generated your own builder, you can use it to write queries for your tables with various clauses and expressions such as joins, sub queries, case expressions, etc. See [API document](https://godoc.org/github.com/ryym/goq/goql) for details of query builder API.

## Collect results

Goq also supports some basic result mappings. Note that you need an actual DB to run the examples of this section. While the examples use [SQLite](https://www.sqlite.org/index.html) and [mattn/go-sqlite3](https://github.com/mattn/go-sqlite3) driver, these code should work with [PostgreSQL](https://www.postgresql.org/) or [MySQL](https://www.mysql.com/) as well.

```sql
-- table definition sample
CREATE countries (
	id INT,
	name varchar(50)
);
CREATE cities (
	id INT,
	name varchar(50),
	country_id INT
);
```

### Without result mapping

Before moving into the description of result mapping, note that you can use Goq only for query constructions. In that case, you build a query by Goq and get results by Go's builtin [`database/sql`](https://golang.org/pkg/database/sql/) package.

```go
package main

import (
	"database/sql"
	"fmt"

	_ "github.com/mattn/go-sqlite3"
	"github.com/ryym/goq"
	"github.com/ryym/goq/dialect"
)

func main() {
	// Connect to the database.
	db, err := sql.Open("sqlite3", "./db.db")
	if err != nil {
		panic(err)
	}

	// Construct a query using Goq and SQLite dialect.
	z := NewBuilder(dialect.SQLite())
	query := z.Select(z.Cities.All()).From(z.Cities)
	q, err := query.Construct()
	if err != nil {
		panic(err)
	}

	// Run the query.
	rows, err := db.Query(q.Query(), q.Args()...)
	if err != nil {
		panic(err)
	}
	defer rows.Close()

	// Scan results.
	var cities []City
	for rows.Next() {
		city := City{}
		rows.Scan(&city.ID, &city.Name, &city.CountryID)
		cities = append(cities, city)
	}
	fmt.Println(cities)
}
```

### With result mapping

Though builtin `database/sql` is so useful, collecting results using `*sql.Rows` is a bit cumbersome. Goq provides simpler ways to collect result rows.

```go
func main() {
	// Use `goq.Open` instead of `sql.Open`
	db, err := goq.Open("sqlite3", "./db.db")
	if err != nil {
		panic(err)
	}

	z := NewBuilder(db.Dialect())
	q := z.Select(z.Cities.All()).From(z.Cities)

	// Collect all cities into a slice.
	var cities []City
	err = db.Query(q).Collect(z.Cities.ToSlice(&cities))
	if err != nil {
		panic(err)
	}
	fmt.Println(cities)

	// Or scan a first row only.
	var city City
	err = db.Query(q).First(z.Cities.ToElem(&city))
	if err != nil {
		panic(err)
	}
	fmt.Println(city)
}
```

As shown above, you can pass a Goq query to `DB.Query` method directly. And it returns a collector runner instead of `*sql.Rows`.  This example uses the `ToSlice` collector which collects rows into a slice and the `ToElem` collector which scans only a first row.

Goq also provides some other collectors to collect rows into a map,  map of slices,  a slice of non-model struct, etc and they can be combined with. The following is more complex example.

```go
// Select some cities with its country.
q := z.Select(
    z.Countries.ID,
    z.Countries.Name,
    z.Cities.All(),
).From(
    z.Countries,
).Joins(
    z.InnerJoin(z.Cities).On(
        z.Cities.CountryID.Eq(z.Countries.ID),
    ),
).Where(
    z.Countries.Population.Lte(500000),
    z.Cities.Name.Like("New%"),
).OrderBy(
    z.Countries.Name,
    z.Cities.Name,
)

var countries []Country
var citiesByCountry map[int][]City

// Collect countries as a slice
// and cities as a map of cities grouped by country ID.
err = db.Query(q).Collect(
    z.Countries.ToUniqSlice(&countries),
    z.Cities.ToSliceMap(&citiesByCountry).By(z.Countries.ID),
)

if err == nil {
    fmt.Println("Complete!", countries, citiesByCountry)
}
```

See [API document](https://godoc.org/github.com/ryym/goq/cllct) for all available collectors.

## Summary

- Goq provides query builder API to help you write queries with ease and type safety.
- Goq allows you to generate custom query builder with table helpers.
- Goq provides result mappers to collect rows into some basic data structures.