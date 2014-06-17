We're using the cancan gem for user authentication. For more in depth information not covered here, see the [official CanCan documentation](https://github.com/ryanb/cancan/wiki)

In a view or controller test if a user has a particular permission using either the CanCan function `can?` or `cannot?`

eg. `if can? :create, User`

These lines follow the basic format `can?|cannot? :action, resource`

User permissions are defined in `app/models/ability.rb` In it, CanCan automatically calls the `current_user` function defined in `application_controller.rb` to the `user` variable.

A line defining a user permission might look like this:

```
if user.role == 'admin'
can :manage, Reservation
end
```

The permission line follows the basic format `can|cannot :action, resource`

`:action` is usually a route method like `:create` `:update` `:destroy` Note that `:read` is an alias for both `:show` and `:index` and that `:update` is an alias for both `:edit` and `:update`. `:manage` is a catch-all term for any and all action you might wish to test for. When `:action` is a route method, CanCan will automatically authorize the resource through the route (after adding the authorization to the controller). However, `:action` does not have to be a route method: it can be any arbitrary symbol.

Note that rules written below other rules take precedence. For instance, 
```
can :manage, User
cannot :change_login, User
```

To add authorization to a controller, add the line `load_and_authorize_resource` at the beginning of the controller. Any user that doesn't have permissions explicitly defined will not
