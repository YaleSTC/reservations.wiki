# Flagging Reservations
`flags` is a [bitmask](http://en.wikipedia.org/wiki/Mask_%28computing%29) that holds miscellaneous booleans.

## Basic Usage
To use any of the currently existing flags, pass the flag's symbol to these methods: `flagged?(flag)`, `flag(flag)`, and `unflag(flag)`.

## Current Flags
* Request, used to remember which reservations started off as requests
* Broken, used to mark a reservation that resulted in broken equipment (NOT YET IMPLEMENTED, see issue [#1216](https://github.com/YaleSTC/reservations/issues/1216))
* lost, used to mark a reservation where the equipment was lost (NOT YET IMPLEMENTED, see issue [#1216](https://github.com/YaleSTC/reservations/issues/1216))
* fined, used to mark a reservation that has incurred a fine (NOT YET IMPLEMENTED, see issue [#1216](https://github.com/YaleSTC/reservations/issues/1216))
* missed_email_sent, used to remember if we've sent a missed notification email so we don't spam users.

## Adding a New Flag
To add a new flag, you will need to add it to the `FLAGS` hash in the reservation model.  

      FLAGS = { request: (1 << 1), broken: (1 << 2), lost: (1 << 3),
                fined: (1 << 4), missed_email_sent: (1 << 5) }

The value that your new flag maps to should be a shift of one greater than whatever the last shift is. In this case, that would be `(1 << 6)`.  

      FLAGS = { request: (1 << 1), broken: (1 << 2), lost: (1 << 3),
                fined: (1 << 4), missed_email_sent: (1 << 5), 
                your_new_flag: (1 << 6) }

You can now use your new flag with the `flagged?(flag)`, `flag(flag)`, and `unflag(flag)` methods!

    
