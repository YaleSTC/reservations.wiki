Reservations now has a script for seeding the database with preload data! To run it, enter rake db:seed in the console. Then you can choose how many User, Category, EquipmentModel, and EquipmentObject records you want to create (as many as you want!).

The seed script also has a minimal mode (`rake db:seed minimal=true`) that will autogenerate app configs and admin accounts along with a set of data.

Some things to keep in mind:
* Can't generate Reservations just yet, unfortunately :(
* If you're starting with an empty database, you'll need to login first to create the admin. The seed script will throw an error otherwise.
* You can't mass delete the records that the seed script generates. If you want to delete them, you'll either have to delete them individually or drop the database and start over. (seeds are meant to fill databases, not empty them!)
* The script is only on rails3_stable right now.
* If you make any changes to these models and/or their validations, the seed script will need to be updated so that it'll still seed valid data. You'll also need to drop your database and re-seed with the updated script, or else Reservations will raise all kinds of validation errors.
* If you do make any changes to these models / validations, comment on [Issue #58](https://github.com/YaleSTC/reservations/issues/58)

Hopefully this'll help make our dev lives easier!


***

_Related to: [Issue #58](https://github.com/YaleSTC/reservations/issues/58)_