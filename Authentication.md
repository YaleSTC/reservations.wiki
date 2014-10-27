### The Basics

* We're using the `Devise` gem
* The `CAS_AUTH` environment variable is used to enable CAS authentication (we use it if it's set to anything, otherwise we use email/password authentication with password reset functionality)
* You shouldn't really switch from one to the other... it will probably break things
  * note the difference in database storage, validation, and code execution
* In development, we're using `dotenv` to simulate the environment variable