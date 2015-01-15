Include two sections, one for Heroku button deployment and one for generalized deployment (e.g. using `rake app:setup` and manual configuration of the application, see [this comment](https://github.com/YaleSTC/reservations/issues/275#issuecomment-69698002)).

Instructions go here:

1. Click on "Deploy to Heroku" button
2. Instructions in Heroku form (w/ screenshots)
  1. set up app name
  2. properly enter `RAILS_HOST_NAME`
3. Post-deployment instructions (screenshots)
  1. set up e-mail authentication configs
  2. change the superuser login info / profile
  3. change the app configs (particularly e-mail)
  4. schedule cron jobs if desired