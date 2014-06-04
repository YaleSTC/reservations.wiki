So, you want to contribute to the Reservations Ruby on Rails app?

Installing Reservations locally
-------------------------------

###Prerequisites
You'll need the following to run Reservations:
* [Ruby 1.9](http://www.ruby-lang.org/), with Bundler
* a database server ([Sqlite](http://www.sqlite.org/), [MySQL](http://www.mysql.com/) or any database supported by Rails)
* [ImageMagick](http://www.imagemagick.org/script/index.php)

###Installing 
First, checkout a copy of Reservations using git:

```
cd /your/code/directory
git clone https://github.com/YaleSTC/reservations.git
cd reservations
```

Rerservations uses [Bundler](http://gembundler.com/) to manage dependencies, so if you don't have it, get it, then install dependencies

```
gem install bundler
bundle install
```


You'll need to edit config/database.yml to point to your database, including the correct user and password. See the [Rails guide](http://guides.rubyonrails.org/getting_started.html#configuring-a-database) for common database examples.

Then, create the database and run migrations to build the structure:

```
rake db:create
rake db:migrate
```

Finally, start the app locally:

```rails server```

Just point your browser to ```localhost:3000``` to start up your local development instance of Reservations