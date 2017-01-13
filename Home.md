## Rails 5

Modify `Gemfile`

```ruby
gem 'rails', '5.0.1'
```

```text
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
```