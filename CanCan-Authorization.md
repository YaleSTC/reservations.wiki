We're using the cancan gem for user authentication. For more in depth information not covered here, see the [official CanCan documentation](https://github.com/ryanb/cancan/wiki)

User permissions are defined in `app/models/ability.rb` In it, CanCan automatically calls the `current_user` function defined in `application_controller.rb` to the `user` variable.

A line defining a user permission might look like this:

```
if user.role == 'admin'
can :manage, Reservation
end
```

The permission line follows the basic format `can|cannot :symbol, resource|:symbol`


