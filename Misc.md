Miscellaneous notes about Goq.

## No nested models

In Goq, a model struct does not have another model struct's pointer or slice. This design greatly simplifies the implementation of Goq, and enforces decoupling of models.

## Tip: Predefined joins

Normally you need to write join columns each time you write a query.

```go
z.From(z.Countries).Joins(
	z.InnerJoin(z.Cities).on(z.Countries.ID.Eq(z.Cities.CountryID)),
)
```

But it is better to define join columns in one place rather than writing them each time. You can achieve this by extending your generated table helpers.

```go
// same package as your generated builder file (goq.go).
package repo

import "github.com/ryym/goq/goql"

// Extend your table helper.
func (ctr *Countries) Cities(cities *Cities) *goql.JoinDef {
	return goql.Join(ctr).On(ctr.ID.Eq(cities.CountryID))
}
```

```go
// You no longer need to write columns in a query.
z.From(z.Countries).Joins(
	z.Countries.Cities(z.Cities),        // INNER JOIN
	z.Countries.Cities(z.Cities).Left(), // LEFT JOIN
)
```

The [goq-bookmark](https://github.com/ryym/goq-bookmark) sample uses this pattern.