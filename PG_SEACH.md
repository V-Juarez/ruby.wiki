[pg_search](https://github.com/Casecommons/pg_search)

Install

```sh
bundle add pg_search
```

Pegamos en `product.rb`

```ruby
  include PgSearch::Model
  pg_search_scope :search_full_text, against: {
    title: 'A',
    subtitle: 'B',
    content: 'C'
  }
```

## Console

```sh
rails console

Product.search_full_text('macbook')
```