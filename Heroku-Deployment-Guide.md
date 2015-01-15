### Welcome to the Reservations Heroku deployment guide. Please select which of the following methods you're using to deploy to Heroku: [Heroku button](#heroku-button) or [Heroku toolbelt / CLI](#heroku-toolbelt).

---

# Heroku Button

Deploying to Heroku with the Heroku button is quick, easy, and a great way to get an instance of Reservations up and running quickly. The steps for a fully-functioning deployment are as follows:

## Set up deployment
1. Click on the "Deploy to Heroku" button in the README
   ![](http://yalestc.github.io/reservations/images/heroku/click_button.png)
2. Create a Heroku account or sign in to your existing account
3. Enter an application name (this must be unique across all users of Heroku)
   ![](http://yalestc.github.io/reservations/images/heroku/app_name.png)
4. Enter the instance hostname for the `RAILS_HOST_NAME` config setting
   ![](http://yalestc.github.io/reservations/images/heroku/host_name.png)
5. Click the "Deploy for Free" button
   ![](http://yalestc.github.io/reservations/images/heroku/click_deploy_button.png)

## Finalize instance configuration
1. When deployment is finished, click on the "Make your first edit" link
   ![](http://yalestc.github.io/reservations/images/heroku/click_edit_link.png)
2. Click on the "Settings" link
   ![](http://yalestc.github.io/reservations/images/heroku/click_settings_button.png)
3. Click on the "Reveal Config Vars" button
   ![](http://yalestc.github.io/reservations/images/heroku/reveal_config_vars.png)
4. Click on the "Edit" button
   ![](http://yalestc.github.io/reservations/images/heroku/edit_config_vars.png)
5. Copy the `MANDRILL_APIKEY` var into the `RES_SMTP_PASSWORD` var and the `MANDRILL_USERNAME` var into the `RES_SMTP_USERNAME` var and click the "Save" button
   ![](http://yalestc.github.io/reservations/images/heroku/copy_email_config.png)
6. Click on the "Resources" link
   ![](http://yalestc.github.io/reservations/images/heroku/click_resources_button.png)
7. Click on the "Scheduler" add-on link
   ![](http://yalestc.github.io/reservations/images/heroku/click_scheduler.png)
8. Schedule hourly (`rake run_hourly_tasks`) and daily (`rake run_daily_tasks`) rake tasks
   ![](http://yalestc.github.io/reservations/images/heroku/configure_scheduler.png)
  * Note that these jobs will consume Heroku resources and can result in your application costing you money. For more information see [here](https://devcenter.heroku.com/articles/scheduler#dyno-hour-costs).

## Edit instance settings
1. Visit your instance (`http://my-reservations-app.herokuapp.com`)
2. Click on the "Sign In" link on the top-right corner
   ![](http://yalestc.github.io/reservations/images/heroku/click_sign_in.png)
3. Log in with the email `email@email.com` and password `passw0rd`
4. Visit the application settings
   ![](http://yalestc.github.io/reservations/images/heroku/click_settings_link.png)
5. Edit the settings to your liking and click on the "Update Settings" button on the bottom of the page; make sure to change the "Admin email" setting to your e-mail address so you receive notifications [screenshot - edit_admin_email.png]
   ![](http://yalestc.github.io/reservations/images/heroku/edit_admin_email.png)
6. Visit your user profile
   ![](http://yalestc.github.io/reservations/images/heroku/click_profile_link.png)
7. Click on the "Edit Information" button on the bottom of the page and edit your profile as desired; make sure to change your "Email" and "Password" at a minimum
   ![](http://yalestc.github.io/reservations/images/heroku/edit_profile.png)

## Have fun!


# Heroku Toolbelt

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