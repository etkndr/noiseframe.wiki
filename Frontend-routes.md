## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/`

This page displays info and screenshots about app features, and has buttons for users to login, signup, or try the song editor.

* `GET /`

## `/profile`

This is the page that is loaded when a user logs in. It displays a list of all created songs and instruments, with buttons to add, edit, or delete either.

* `GET /profile`

## `/new-song`

This page displays an editor for creating a new song, with inputs for song title and BPM, buttons to add or delete tracks, and a note editor for each track. Every track also has volume and instrument options.

* `GET /song/:id`
* `POST /song/:id`

## `/song/:id`

This page displays the same content as `/new-song`, but loads data from the currently chosen saved song, and has a "Delete" button to remove the current song. 

* `GET /song/:id`
* `PUT /song/:id`
* `DELETE /song/:id`

## `/new-instrument`

This page displays an editor for creating a new instrument, which has an input for instrument name, a dropdown to select instrument type, and parameters to edit based on the selected type.

* `GET /instrument/:id`

## `/instrument/:id`

This page displays the same content as `/new-instrument`, but loads data from the currently chosen saved instrument, and has a "Delete" button to remove the current instrument. 

* `GET /instrument/:id`
* `PUT /instrument/:id`
* `DELETE /instrument/:id`