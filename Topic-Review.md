## Flatiron Store

### Objectives

+ integrate sessions into a Rails application
+ define and use custom instance methods
+ use helper methods in your views

### Setup

This is a huge lab - to begin, make sure your schema has been created and your basic model associations are done. Run `rake db:seed` to get some data into your database.

#### Migrations

```ruby
class CreateCarts < ActiveRecord::Migration
  def change
    create_table :carts do |t|
      t.timestamps null: false
    end
  end
end
```

```ruby
class CreateItems < ActiveRecord::Migration
  def change
    create_table :items do |t|
      t.string :title
      t.integer :price
      t.integer :inventory
      t.integer :category_id
      t.timestamps null: false
    end
  end
end
```

```ruby
class CreateCategories < ActiveRecord::Migration
  def change
    create_table :categories do |t|
      t.string :title
      t.timestamps null: false
    end
  end
end


```

```ruby
class CreateLineItems < ActiveRecord::Migration
  def change
    create_table :line_items do |t|
      t.integer :cart_id
      t.integer :item_id
      t.integer :quantity, default: 1
      t.timestamps null: false
    end
  end
end
```

```ruby
class CreateOrders < ActiveRecord::Migration
  def change
    create_table :orders do |t|
      t.integer :user_id
      t.integer :cart_id
      t.string :status
      t.integer :total
      t.timestamps null: false
    end
  end
end
```

#### Models

```ruby
class Cart < ActiveRecord::Base
  has_many :line_items
  has_many :items, through: :line_items

end
```

```ruby
class Category < ActiveRecord::Base
  has_many :items
end
```

```ruby
class Item < ActiveRecord::Base

  belongs_to :category
  has_many :line_items
end
```


```

```ruby
class LineItem < ActiveRecord::Base
  belongs_to :item
  belongs_to :cart
end

```

```ruby
class Order < ActiveRecord::Base
  belongs_to :cart
  has_many :items, through: :cart

end

```