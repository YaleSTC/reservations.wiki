* In `config/routes.rb`, comment out the activeadmin routes line to improve development speed. AA has a bug where it regenerates too much data in development mode, drastically slowing down page load times. Just make sure not to push this change to master!

* Can't start your rails s due to an execjs runtime error? Make sure `therubyracer` is uncommented out in your gemfile.

* No css or javascript in production mode? Run `RAILS_ENV=production rake assets:precompile` and make sure `config/environments/production.rb` line `config.serve_static_assets` is set to `true`. Webservers serve static assets automatically but when 'testing' production make sure to set this manually.

* `No dRB server running`? Make sure to run `spork` in another terminal window to drastically improve the speed of rspec