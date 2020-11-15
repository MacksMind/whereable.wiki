## Joins

Whereable references a single model per filter string, but you can use ActiveRecord's `#merge` method to filter multiple tables.
```ruby
Post.whereable(params[:post_filter]).joins(:user).merge( User.whereable(params[:user_filter]) )
```
So if params is:
```ruby
{
  post_filter: 'publish_at < 2020-11-15',
  user_filter: 'username in (Morpheus, Trinity)',
}
```
Then the SQL query is:
```SQL
SELECT "posts".*
FROM "posts"
INNER JOIN "users" ON "users"."id" = "posts"."user_id"
WHERE "posts"."publish_at" < '2020-11-15 00:00:00'
AND "users"."username" IN ('Morpheus', 'Trinity')
```
