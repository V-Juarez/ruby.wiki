## generate User

```sh
rails generate model User email:string:uniq username:string:uniq password_digest:string
```

`model/user.rb`

```ruby
  class User < ApplicationRecord
    has_secure_password

    validates :email, presence: true, uniqueness: true
    validates :username, presence: true, uniqueness: true
    validate :password, length: { minimun: 6 }
  end
```

Descomentar`bcrypt` de Gemfile
```rb
gem "bcrypt", "~> 3.1.7"
```

routes

```ruby
  namespace :authentication do
    resources :users, only: [:new, :create]
  end
```
