### Welcome to the Reservations Heroku deployment guide. 

---

# AWS S3 Setup (REQUIRED)

In order to upload images / documentation for equipment models, you'll need [Amazon S3](https://aws.amazon.com/s3/) for hosting static files. Please hit the "Try Amazon S3 for Free" button on that page to [set up your AWS S3 account](http://docs.aws.amazon.com/AmazonS3/latest/gsg/SigningUpforS3.html) and [create an S3 Bucket](http://docs.aws.amazon.com/AmazonS3/latest/gsg/CreatingABucket.html). You'll also have to [obtain access credentials](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSGettingStartedGuide/AWSCredentials.html). Before proceeding, make sure you have your **Bucket Name**, **Region**, **Access Key ID**, and **Secret Access Key** written down.

---

# Deployment Instructions

### Initialize Heroku app

1. Make sure you've installed the [Heroku Toolbelt](https://toolbelt.heroku.com/)
2. Authenticate using your Heroku credentials
   ```
   heroku login
   ```

3. Download the Reservations source code
   ```
   git clone https://github.com/YaleSTC/reservations.git
   ```

4. Copy config files (`YOUR_OS` is your operating system abbreviation, i.e. `fedora`, `osx`, or `ubuntu`)
   ```
   cp config/database.yml{.example.YOUR_OS,}
   cp config/secrets.yml{.example,}
   ```

5. From within the `reservations` directory (you can type `cd reservations`), create your Heroku app

   ```
   heroku create [APP_NAME]
   ```

   (note that `APP_NAME` is optional)
6. Set the custom buildpack (see [here](https://devcenter.heroku.com/articles/buildpacks#using-a-custom-buildpack) for more info)

   ```
   heroku buildpacks:set https://github.com/orenyk/heroku-buildpack-ruby
   ```


### Install add-ons
1. Install a MySQL add-on for your database

   ```
   heroku addons:add cleardb:ignite
   ```
1. Install the mandrill add-on for e-mail

   ```
   heroku addons:add sendgrid:starter
   ```

2. Install the scheduler add-on for cron jobs

   ```
   heroku addons:add scheduler:standard
   ```

### Set config variables and cron jobs
For more information about the various configuration parameters, see [this page](https://github.com/YaleSTC/reservations/wiki/Configuration).

0. Make sure `rake` is installed
   ```
   bundle install
   ```

1. Generate all the secret keys / tokens

   ```
   heroku config:set DEVISE_SECRET_KEY="$(bundle exec rake secret)"
   heroku config:set DEVISE_PEPPER="$(bundle exec rake secret)"
   heroku config:set SECRET_KEY_BASE="$(bundle exec rake secret)"
   ```
2. Configure the e-mail settings

   ```
   heroku config:set RES_SMTP_DOMAIN=herokuapp.com
   heroku config:set RES_SMTP_ADDRESS=smtp.sendgrid.net
   heroku config:set RES_SMTP_PORT=587
   heroku config:set RES_SMTP_AUTH=1
   heroku config:set RES_SMTP_USERNAME="$(heroku config:get SENDGRID_USERNAME)"
   heroku config:set RES_SMTP_PASSWORD="$(heroku config:get SENDGRID_PASSWORD)"
   ```
3. Configure the hostname for e-mail links

   ```
   heroku config:set RAILS_HOST_NAME=$(heroku info -s | grep web_url | cut -d/ -f3)
   ```
4. Enable static asset serving

   ```
   heroku config:set SERVE_STATIC=1
   ```
5. Set up the gem groups

   ```
   heroku config:set RAILS_GROUPS=heroku
   ```
6. Set up the MySQL credentials

   ```
   heroku config:set DATABASE_URL=$(heroku config:get CLEARDB_DATABASE_URL | sed 's/mysql/mysql2/g')
   ```

7. Enter your Amazon AWS credentials and S3 bucket name (see [above](#aws-s3-setup-required) for details). Do **not** include the brackets below!

   ```
   heroku config:set S3_BUCKET_NAME=[YOUR S3 BUCKET NAME]
   heroku config:set AWS_S3_REGION=[YOUR AWS S3 BUCKET REGION]
   heroku config:set AWS_ACCESS_KEY_ID=[YOUR AWS ACCESS KEY ID]
   heroku config:set AWS_SECRET_ACCESS_KEY=[YOUR AWS SECRET ACCESS KEY]
   ```

8. Set up cron jobs through the Heroku website
  1. Visit your application dashboard (`https://dashboard.heroku.com/apps/[APP_NAME]/resources`)
  2. Click on the scheduler add-on
     [![](http://yalestc.github.io/reservations/images/heroku/click_scheduler.png)](http://yalestc.github.io/reservations/images/heroku/click_scheduler.png)
  3. Schedule hourly (`rake run_hourly_tasks`) and daily (`rake run_daily_tasks`) rake tasks
     [![](http://yalestc.github.io/reservations/images/heroku/configure_scheduler.png)](http://yalestc.github.io/reservations/images/heroku/configure_scheduler.png)
    * Note that these jobs will consume Heroku resources and can result in your application costing you money.
9. (Optional) Set up CAS authentication

   ```
   heroku config:set CAS_AUTH=1
   heroku config:set CAS_BASE_URL=https://[YOUR.CAS.URL]
   ```

### Push code to heroku
   ```
   git push heroku [branch_name:]master
   ```
   (note that you can push a different branch from `master` to Heroku, but you must push it to the `master` branch *on* Heroku)


### Initialize your application settings
1. Load the database schema

   ```
   heroku run rake db:schema:load
   ```

2. Run the following command to go through the application setup script. Follow the prompts to set up your user account and the application settings

   ```
   heroku run rake app:setup
   ```

3. (Optional) Seed your database with dummy data

   ```
   heroku run rake db:seed
   ```

### Have fun!
* Visit our [documentation site](http://yalestc.github.io/reservations) for instructions on how to use your new app!

## Heroku Button [NO LONGER WORKS]

~~Deploying to Heroku with the Heroku button is quick, easy, and a great way to get an instance of Reservations up and running quickly. The steps for a fully-functioning deployment are as follows:~~ [NO LONGER WORKS]

### Set up deployment
1. Click on the "Deploy to Heroku" button in the README
   [![](http://yalestc.github.io/reservations/images/heroku/click_button.png)](http://yalestc.github.io/reservations/images/heroku/click_button.png)
2. Create a Heroku account or sign in to your existing account
3. Enter an application name (this must be unique across all users of Heroku)
   [![](http://yalestc.github.io/reservations/images/heroku/app_name.png)](http://yalestc.github.io/reservations/images/heroku/app_name.png)
4. Enter the instance hostname for the `RAILS_HOST_NAME` config setting
   [![](http://yalestc.github.io/reservations/images/heroku/host_name.png)](http://yalestc.github.io/reservations/images/heroku/host_name.png)
5. Enter your Amazon AWS credentials and S3 bucket name (see [above](#aws-s3-setup-required) for details)
   [![](http://yalestc.github.io/reservations/images/heroku/aws.png)](http://yalestc.github.io/reservations/images/heroku/aws.png)
6. Click the "Deploy for Free" button
   [![](http://yalestc.github.io/reservations/images/heroku/click_deploy_button.png)](http://yalestc.github.io/reservations/images/heroku/click_deploy_button.png)

### Finalize instance configuration
1. When deployment is finished, click on the "Manage App" button
   [![](http://yalestc.github.io/reservations/images/heroku/click_edit_link.png)](http://yalestc.github.io/reservations/images/heroku/click_edit_link.png)
2. Click on the "Settings" link
   [![](http://yalestc.github.io/reservations/images/heroku/click_settings_button.png)](http://yalestc.github.io/reservations/images/heroku/click_settings_button.png)
3. Click on the "Reveal Config Vars" button
   [![](http://yalestc.github.io/reservations/images/heroku/reveal_config_vars.png)](http://yalestc.github.io/reservations/images/heroku/reveal_config_vars.png)
4. Click on the "Edit" button
   [![](http://yalestc.github.io/reservations/images/heroku/edit_config_vars.png)](http://yalestc.github.io/reservations/images/heroku/edit_config_vars.png)
5. Copy the `SENDGRID_PASSWORD` var into the `RES_SMTP_PASSWORD` var and the `SENDGRID_USERNAME` var into the `RES_SMTP_USERNAME` var and click the "Save" button
   [![](http://yalestc.github.io/reservations/images/heroku/copy_email_config.png)](http://yalestc.github.io/reservations/images/heroku/copy_email_config.png)
6. Click on the "Resources" link
   [![](http://yalestc.github.io/reservations/images/heroku/click_resources_button.png)](http://yalestc.github.io/reservations/images/heroku/click_resources_button.png)
7. Click on the "Scheduler" add-on link
   [![](http://yalestc.github.io/reservations/images/heroku/click_scheduler.png)](http://yalestc.github.io/reservations/images/heroku/click_scheduler.png)
8. Schedule hourly (`rake run_hourly_tasks`) and daily (`rake run_daily_tasks`) rake tasks
   [![](http://yalestc.github.io/reservations/images/heroku/configure_scheduler.png)](http://yalestc.github.io/reservations/images/heroku/configure_scheduler.png)
  * Note that these jobs will consume Heroku resources and can result in your application costing you money. For more information see [here](https://devcenter.heroku.com/articles/scheduler#dyno-hour-costs).

### Edit instance settings
1. Visit your instance (`http://my-reservations-app.herokuapp.com`)
2. Click on the "Sign In" link on the top-right corner
   [![](http://yalestc.github.io/reservations/images/heroku/click_sign_in.png)](http://yalestc.github.io/reservations/images/heroku/click_sign_in.png)
3. Log in with the email **`email@email.com`** and password **`passw0rd`**
4. Visit the application settings
   [![](http://yalestc.github.io/reservations/images/heroku/click_settings_link.png)](http://yalestc.github.io/reservations/images/heroku/click_settings_link.png)
5. Edit the settings to your liking and click on the "Update Settings" button on the bottom of the page; make sure to change the "Admin email" setting to your e-mail address so you receive notifications
   [![](http://yalestc.github.io/reservations/images/heroku/edit_admin_email.png)](http://yalestc.github.io/reservations/images/heroku/edit_admin_email.png)
6. Visit your user profile
   [![](http://yalestc.github.io/reservations/images/heroku/click_profile_link.png)](http://yalestc.github.io/reservations/images/heroku/click_profile_link.png)
7. Click on the "Edit Information" button on the bottom of the page and edit your profile as desired; make sure to change your "Email" and "Password" at a minimum
   [![](http://yalestc.github.io/reservations/images/heroku/edit_profile.png)](http://yalestc.github.io/reservations/images/heroku/edit_profile.png)

### Have fun!
* Visit our [documentation site](http://yalestc.github.io/reservations) for instructions on how to use your new app!
* If you want to clear the database and start fresh, you should run the following from the command line with the Heroku remote set up properly (see [here](https://devcenter.heroku.com/articles/git-clone-heroku-app) for more info):

  ```
  heroku pg:reset DATABASE_URL
  heroku run rake db:schema:load
  heroku run rake app:setup
  ```

Follow the instructions to set up your user profile and application settings and continue from there!

