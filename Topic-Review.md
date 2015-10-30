## Flatiron Store

### Objectives

+ integrate sessions into a Rails application
+ define and use custom instance methods
+ use helper methods in your views

### Setup/Starter Code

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

#### Controllers

```ruby
class StoreController < ApplicationController
  
  def index
    @categories = Category.all
    @items = Item.all
  end
end
```

### Review

After going through the starter code, walk through the basic flow of how a shopping cart works using Amazon. **An important takeaway from this lab is that we're building out an interface in our models that we want to use in our controllers.** Think about how you might use this interface in your controller. 

For example, Amazon probably has a model representing a `Cart` in their domain. When you click the "Add to Cart" button, that cart could have a method called `add_to_cart` which takes your `item_id` as an argument. 

Running rspec, we see that most of our failures are dependent upon the cart's `add_item` method. This method takes an item_id and returns a line_item which is saved by the spec.

Let's stub this out now. 

```ruby
  def add_item(item_id)
    LineItem.new(item_id: item_id, cart_id: self.id)
  end
```

This gets a bunch of our model tests passing. We also see that if we already have a line item associated with the given item, we should simply increment the quantity by one instead of creating a new line item. 

```ruby
   line_item = LineItem.find_by(item_id: item_id, cart_id: self.id)
    if line_item
      line_item.quantity += 1
    else
      line_item = self.line_items.build(item_id: item_id)
    end
    line_item
```

Our line item method is now working as the test expects. While we're here, we need a method called `total` which will tell us the entire total price of all of the line items in the cart.

```ruby
  def total
    total = 0
    line_items.each do |line_item|
      total += (line_item.quantity * line_item.item.price)
     end
     total
  end
```

Or you could do it like this:

```ruby
  def total
    line_items.map { |line_item| line_item.item.price * line_item.quantity }.inject(:+)
  end
```

Now, let's move onto our Order model. When we click "Checkout," we want to take the cart that the user's given us and create an order based on the items that are inside. 

```ruby
  def self.create_from_cart(cart)
    self.create(cart: cart, total: cart.total)
  end
```

What else should an order do when a user checks out? We'll need to give the order a status of "submitted" and change the inventory of all of the products.

```ruby
  def change_order_status
    self.status = "submitted"
  end

  def change_inventory
    self.cart.line_items.each do |line_item|
      line_item.item.inventory -= line_item.quantity
      line_items.item.save
    end
  end
```

Our model tests are now passing - let's move on to the feature tests. 

### Feature Tests

We have a view built out for us already - it lists out each item with an "Add to Cart" button. Clicking this button takes use to the `create` action in our LineItems controller, which is currently undefined. 

When we run rspec, we see a bunch of errors about no `cart_id` in the session. This is the moment in time when we need to create a cart in our session. 

First, let's add a create action in our line items controller. This is the moment in time when we'll need to 1. check if we have any cart information stored in the session. If so, add an item to that cart. Otherwise, we'll need to create a cart first and then add to it. In pseudo-code, this would look something like: 

```ruby
class LineItemsController < ApplicationController

  def create
    # check to see if the user has a cart already
    # if they do, add an item to that cart
    # otherwise, create a new cart and then add to it
  end

```

Let's actually code this out:

```ruby
class LineItemsController < ApplicationController

  def create
    if session[:cart_id]  # check to see if the user has a cart already
      cart = Cart.find(session[:cart_id])
    else
      cart = Cart.create
      session[:cart_id] = cart.id
    end
    new_item = cart.add_item(params[:item_id])
    new_item.save
    redirect_to cart_path(cart)
  end

```

This will work, but now this LineItems create action knows an awful lot about creating carts. Let's abstract this into a method in our application controller called `initialize_cart`. 

```ruby
class ApplicationController < ActionController::Base

  def initialize_cart
    if session[:cart_id]  # check to see if the user has a cart already
      @cart = Cart.find(session[:cart_id])
    else
      @cart = Cart.create
      session[:cart_id] = @cart.id
    end
  end

```

We can now call on this method before our create action in the LineItemsController.

```ruby
class LineItemsController < ApplicationController
  before_action :load_cart, only: [:create]

  def create
    new_item = @cart.add_item(params[:item_id])
    new_item.save
    redirect_to cart_path(@cart)
  end
    
end
```

