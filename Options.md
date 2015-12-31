The core code expects a function `_context(name)` that returns a function, with one parameter, that maps to a storage element for `name`. The function returned must do the following:

* Return the value associated with the name.
* If the parameter is given and not null, set the value of the storage element to the given value.

## Keys

`alphanum-case` Case of random alphanumeric strings. (Options: 'lower', 'upper', 'mixed' (not yet supported).)

`alphanum-maxlength` Maximum length for random alphanumeric strings.

`alphanum-minlength` Minimum length for random alphanumeric strings.

`canada-phonenumber-areacodes` List of area codes to use on sample phone numbers (when Canada is the selected country).

`country` Slug indicating the current selected country.

`custom` Array of custom patterns defined by the user.

`language` Slug indicating the current selected language.

`us-phonenumber-areacodes` List of area codes to use on sample phone numbers (when USA is the selected country).

