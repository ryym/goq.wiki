Using `go generate`, you can generate your custom query builder containing table helpers for your models. It helps you write queries for your tables.

```go
//go:generate goq
```

To generate a custom query builder, define your model structs and list them as fields of a struct named `Tables`.

```go
type Country struct {
	ID   int `goq:"pk"`
	Name string
}

type City struct {
	ID        int `goq:"pk"`
	Name      string
	CountryID int
}

type Address struct {
	ID     int `goq:"pk"`
	Name   string
	CityID int
}

// ...

//go:generate goq

type Tables struct {
	countries Country
	cities    City
	addresses Address
	// ...
}
```
Though this example defined models and `Tables` in the same package, model structs can be defined in another package as well. However the `go:generate goq` comment must exist in the same package as `Tables` struct.
Once you run `go generate`, Goq will generate `goq.go` file which contains a custom builder something like this:

```go
// ...

type Countries struct {
	goql.Table
	*cllct.ModelCollectorMaker
	ID   *goql.Column
	Name *goql.Column
}

func NewCountries(alias string) *Countries {
	// ...
}

func (t *Countries) As(alias string) *Countries {
	return NewCountries(alias)
}

// ... other table helpers ...

type Builder struct {
	*goq.Builder
	Countries *Countries
	Cities    *Cities
	Addresses *Addresses
}

func NewBuilder(dl dialect.Dialect) *Builder {
	return &Builder{
		Builder:   goq.NewBuilder(dl),
		Countries: NewCountries(""),
		Cities:    NewCities(""),
		Addresses: NewAddresses(""),
	}
}
```

Now you can use this builder to construct queries.

```go
func ListCities(db *goq.DB) ([]City, error) {
	z := NewBuilder(db.Dialect())
	q := z.Select(z.Countries.All()).
		From(z.Countries).
		OrderBy(z.Countries.ID.Desc())

	var cities []City
	err := db.Query(q).Collect(z.Cities.ToSlice(&cities))
	return cities, err
}
```

## Meta data and customization

By default, Goq converts a field name to a column name based on this assumption:

- A field name uses pascal case (e.g. `UserID`, `CreatedAt`)
- A column name uses snake case (e.g. `user_id`, `created_at`)

```go
q := z.Select(z.Cities.CountryID)
query, _ := q.Construct()

// Table helpers generate a query using snake case.
fmt.Println(query.Query())
// Output: SELECT "cities"."country_id"
```

So if your tables meet this convention, no further configuration is needed. But you can also override this conversion rule if necessary by Go's struct tags. And the struct tags allow us to specify some other meta data as well. Struct tags are available for model structs and `Tables` structs.

### Model meta data

- `pk`: This indicates that the column represented by the field is a primary key of the table. This primary key information is required to use some collectors such as `ToUniqSlice` (TODO: link).
- `-`: This indicates that the field is not a column.
- `name`: This specifies the column name explicitly.

Example:

```go
type Tech struct {
	// `id` is a primary key.
	ID   int `goq:"pk"`
	Name string

	// Map `Desc` field to the `description` column.
	Desc string `goq:"name:description"`

	// Declare a non-column field.
	AdditionalDesc bool `goq:"-"`

	// Unexported fields are always ignored.
	secret string
}
```

### Tables meta data

- `helper`: This specifies a generated helper name.

Example:

```go
type Tables struct {
	// Generate `Techs` table helper instead of `Technologies`.
	technologies models.Techs `goq:"helper:Techs"`
}
```

## Goq command usage

```bash
goq [flags] <[filename]>
```

The default file name is `goq.go`.


### Flags

- `-test`: Goq generates a file in the same package with `Tables` struct. If your `Tables` are in a test package instead of a normal package, you need to add `-test` flag to generate a file in the test package.

```go
package some_test

//go:generate goq -test

type Tables struct {
	// ...	
}
```