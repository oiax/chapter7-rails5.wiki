## Rails 5

Modify `Gemfile`

```ruby
gem 'rails', '5.0.1'
```

```text
$ bundle update
$ bin/rake db:setup
```

```text
Database 'db/development.sqlite3' already exists
Database 'db/test.sqlite3' already exists
rake aborted!
ActiveRecord::NoEnvironmentInSchemaError: 

Environment data not found in the schema. To resolve this issue, run: 

        bin/rails db:environment:set RAILS_ENV=development


Tasks: TOP => db:schema:load => db:check_protected_environments
(See full trace by running task with --trace)
```

```text
$ bin/rails db:environment:set RAILS_ENV=development
$ bin/rake db:setup
```

```text
kuroda@sigma% bin/rake db:setup                                                        [~/edu/oiax/2017_chukyu/chapter7]
Database 'db/development.sqlite3' already exists
Database 'db/test.sqlite3' already exists
-- create_table("articles", {:force=>:cascade})
   -> 0.1415s
-- create_table("members", {:force=>:cascade})
   -> 0.1329s
-- initialize_schema_migrations_table()
   -> 0.0004s
-- create_table("articles", {:force=>:cascade})
   -> 0.0722s
-- create_table("members", {:force=>:cascade})
   -> 0.1088s
-- initialize_schema_migrations_table()
   -> 0.0935s
Creating members...
Creating articles...
```
