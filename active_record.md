# Active Record

Active Record is an ORM for Ruby on Rails, but before we get into what Active Record gives us, lets talk about what an ORM is. ORM stands for Object Relational Mapping. It is the M in the MVC (Model View Controller) pattern, which, in short, is a technique for structuring and working on a software development project. With ORMs we are provided a series of tools and data objects that allows us to more easily interact with our database.

From [Active Record](https://edgeguides.rubyonrails.org/active_record_basics.html) docs:

> Active Record gives us several mechanisms, the most important being the ability to:
> 
>   * Represent models and their data.
>   * Represent associations between these models.
>   * Represent inheritance hierarchies through related models.
>   * Validate models before they get persisted to the database.
>   * Perform database operations in an object-oriented fashion.

So in this post I want to talk about, and create a sort of cheatsheet for the associations and the queries you can do with Active Record. In most cases it eliminates the need for writing SQL.

### Associations

* has one
   - Used when you want to add a single relationship
   - `has_one: account`
* has many
   - Add to the model to create a one to many relationship
   - `has_many: books`
* belongs to
   - Add to model to create a one to one relationship
   - `belongs_to: authors`
* has one through
   - Add to model to create a has one relationship through another model
   - `has_one: account_transactions, through: account`
* has many through
   - Add to model to create a many to many relationship
   - `has_many: books, through: author`
* has and belongs to
   - A way to create a joint table that references just the ids of the models
   - `has_and_belongs_to: author`

I'll also mention there is a **polymorphic** relationship that you can create that basically allows you to have two similar models added to another as the same entry. For example, you can have a teaching assistant model that `belongs_to: ta_duty, polymorphic: true` and two models that have TAs like a class and a lab model both having the following: `has_many :teaching_assistants, as: :ta_duty`.

### Queries

Below is a list of methods used to query the database taken from the [documentation](https://guides.rubyonrails.org/active_record_querying.html) along with the SQL equivalent since it's not the worst idea to know what happens behind the curtain:

* first
   - This method returns the first instance of that database `Users.first`
   - `SELECT * FROM users ORDER BY users.id ASC LIMIT 1`
   - You can also pass in an argument to get the ones that come after the first instance `Users.first(2)
   - `SELECT * FROM users ORDER BY users.id ASC LIMIT 2`
* last
   - Similar to first but instead returning the last elements. You can also pass in an argument to get more than just the last one `Users.last(3)`
   - `SELECT * FROM users ORDER BY users.id DESC LIMIT 3`
* find
   - This one uses the primary key as the argument to find an instance of that model `Users.find(1)
   - `SELECT * FROM users WHERE (users.id = 1) LIMIT 1`
   - You can also use an array of ids to get multiple instances `Users.find([1,5])` or `Users.find(1,5)`
   - `SELECT * FROM users WHERE (users.id IN (1,5))`
* take
   - This one queries the database for any record without implicit ordering(random). `Users.take`
   - `SELECT * FROM users LIMIT 1`
   - You can also take multiple instances by adding an argument `Users.take(2)`
   - `SELECT * FROM users LIMIT 2`
* find_by
   - This method allows you to query a database looking for the first instance that matches the params
   - `User.find_by(name: "John")`
   - `SELECT * FROM users WHERE (users.name = "John") LIMIT= 1`
* where
   - This allows you to set conditions for what you're searching for and return all that match as opposed to just one as is the case with find_by
   - `User.where(active: true)` or `User.where('active' => true)` returns all active users
   - `SELECT * FROM users WHERE (users.active = 1)`
   - You can also use a range (..) to look for certain params
   - `Users.where(created_at: (Time.now.midnight - 1.day)..Time.now.midnight)`
   - `SELECT * FROM users WHERE (users.created_at BETWEEN '2019-08-29 00:00:00' AND '2019-08-30 00:00:00')`
   - You can add the method `.not` to look for conditions that don't match the arguments
   - `User.where.not(active: true)` returns all users who are not active
   - `SELECT * FROM users WHERE (users.active != 1)`
   - Also, you can add the method `.or` to add another condition to check for
   - `User.where(current_user: true).or(User.where(active: true))` returns current user or all active users
   - `SELECT * FROM users WHERE (users.current_user = 1 OR clients.active = 1)`
* pluck
   - You can add this to your query to only get certain data from your instance `User.find(1).pluck(:name)`
   - `SELECT name FROM users WHERE (users.id = 1) LIMIT = 1`
* includes
   - Lets us eager load a number of associations to our table in order to reduce the number of queries made
   - Below we have some ruby code and the sql created from it that eager loads the comments association to the users so, when the map runs, it isn't creating a separate query for looking up each association
```Ruby
users = User.include(:comments).limit(10)
users.map {|user| puts user.comment.content}
```
```sql
SELECT * FROM users LIMIT 10
SELECT comments.* FROM comments
  WHERE (comments.client_id IN (1,2,3,4,5,6,7,8,9,10))
```
* joins
   - Lets us query associated records in one query by adding the associations
   - `User.joins(:comments)` this will return a User object for all users that have made comments and create the following SQL:
```sql
SELECT users.* FROM users
   INNER JOIN comments ON comments.user_id = users.id
``` 
* calculation methods
   - Count: returns a number of records found `User.count`
   - Average: returns a floating number representing the average value in the field `User.average("orders_placed")`
   - Minimum: returns the minimum value in a field `User.minimum("age")`
   - Maximum: returns the maximum value in a field `User.maximum("age")`
   - Sum: returns the sum of all fields in a table `User.sum("orders_placed")

Note: A lot of these methods won't return an `ActiveRecord::RecordNotFound` unless you add a bang at the end of your method call. `Users.first!`

Hopefully, this post has helped discover some of the tools Active Record provides as well as how to set up the associations for your tables. If you haven't looked at their documentation before I highly encourage it since it is well written and it's made working with it a pleasant experience.