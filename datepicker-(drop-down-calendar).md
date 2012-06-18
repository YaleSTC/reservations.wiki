## Project and implementation info

https://github.com/albertopq/jquery_datepicker

Added to Reservations/rails3_upgrade branch on 2012.06.12 by @dgoerger in order to give a popup calendar for selection of start_date and due_date.

## Where / How we use it

&lt;%= datepicker_input "[model_name, e.g. user]", "[name of datafield, e.g. birthday]" :value =&gt; cart.start_date.strftime('%m/%d/%Y') %&gt;


### Files edited
* Gemfile => gem 'jquery_datepicker'
* application.js => require jquery, jquery-ujs, jquery-ui (on separate lines, in that order)
* **views/reservations/_cart_sidebar.html.erb**, in the above syntax
* **views/catalog/_quicksearch.html.erb**, in the above syntax
* **controllers/application_controller.rb**, the **update_cart** function
* **controllers/catalog_controller.rb**, the *update_cart** function

## Things to watch out for
* If dataTables is broken, datepicker might be, also. Fixing dataTables seems to resolve the issue.
* We need to make sure in the controller to indicate that the datepicker input is in the format '%m/%d/%Y' format. If not, rails will assume it's in '%d/%m/%Y' format and give errors for any inputted day past twelve (since there are not thirteen months).
* If you modify Datepicker formatting (e.g. we disable selection of dates-past), you will need to execute the code AFTER the partials containing Datepicker have loaded. Unfortunately (document).ready() executes as soon as the DOM tree is loaded, and the partials aren't loaded by that time. You'll need to use something like:

var datePickerOptions = function() { /* datepicker prefs */ };

window.addEventListener ?

window.addEventListener("load",datePickerOptions,false) :

window.attachEvent && window.attachEvent("onload",datePickerOptions);

**ref:** https://ckon.wordpress.com/2008/07/25/stop-using-windowonload-in-javascript/