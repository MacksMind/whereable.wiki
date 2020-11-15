## Joins

Whereable references a single model per filter string, but you can use ActiveRecord's `#merge` method to filter multiple tables.
```ruby
Post.whereable(params[:post_filter]).joins(:user).merge( User.whereable(params[:user_filter]) )
```
So if params is:
```ruby
{
  post_filter: "publish_at between '2020-11-01 12:00 EST' and '2020-11-15 23:59:59 EST'",
  user_filter: "username in (Morpheus, Trinity)",
}
```
Then the SQL query is:
```SQL
SELECT "posts".*
FROM "posts"
INNER JOIN "users" ON "users"."id" = "posts"."user_id"
WHERE "posts"."publish_at" BETWEEN '2020-11-01 17:00:00' AND '2020-11-16 04:59:59'
AND "users"."username" IN ('Morpheus', 'Trinity')
```
