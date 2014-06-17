We're using the cancan gem for user authentication. For more in depth information not covered here, see the [official CanCan documentation](https://github.com/ryanb/cancan/wiki)

###Testing User Permissions

In a view or controller test if the current user has a particular permission using either the CanCan function `can?` or `cannot?`

eg. `if can? :create, User` will return `true` if the current user is authorized to create users, and false otherwise.

These lines follow the basic format `can?|cannot? :action, resource`

###Defining User Permissions

User permissions are defined in `app/models/ability.rb` In it, CanCan automatically calls the `current_user` function defined in `application_controller.rb` to the `user` variable.

A line defining a user permission might look like this:

```
if user.role == 'admin'
can :manage, Reservation
end
```

The permission line follows a similar basic format `can|cannot :action, resource`

`:action` is typically a route method like `:create` `:update` or `:destroy`. Note that `:read` is an alias for both `:show` and `:index` and that `:update` is an alias for both `:edit` and `:update`. `:manage` is a catch-all term for any and all action you might wish to test for.

Note that rules written below other rules take precedence. For instance, 
```
can :manage, User
cannot :change_login, User
```

To add authorization to a controller, add the line `load_and_authorize_resource` at the beginning of the controller. Any user that doesn't have permissions explicitly defined will not
