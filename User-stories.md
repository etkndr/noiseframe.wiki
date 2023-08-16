## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Songs

### Create a song

* As a logged in user or guest, I want to be able make a new song.
  * When I'm on the `/new-song` page:
    * I can change the song's BPM.
    * I can add and remove tracks.
    * I can change a track's volume, instrument, and notes.

### Viewing songs

* As a logged in user, I want to be able to view all songs that I have created and saved.
  * When I'm on the `/profile` page:
    * I can view a list of all my songs ordered by most recently saved.

* As a logged in user, I want to be able to select a song to play or edit by clicking on it.
  * When I'm on the `/songs/:id` page:
    * I can click "Play" and "Stop" to listen to the song.
    * I can see and edit a song's BPM.
    * I can see an overview of all tracks and associated notes.
    * I can remove, add, or edit tracks.
    * I can change a track's notes, instrument, and volume.

### Updating songs

* As a logged in user, I want to be able to save changes I make to a song and its tracks.
  * When I'm on the `/songs/:id` page and click "Save", changes are saved for:
    * Song name
    * Song BPM
    * Number of tracks
    * Track names
    * Track instruments
    * Track volumes
    * Track notes

### Deleting songs

* As a logged in user, I want to be able to delete my songs by clicking a "Delete" button associated with the song.
  * When I'm on the `/songs` or `/songs/:id` page:
    * I can click "Delete" to permanently delete a song I have saved.
    * I want the song and all of its data to be removed from my list of saved songs.

## Instruments

### Create an instrument

* As a logged in user, I want to be able to make a new instrument.
  * When I'm on the `/new-instrument` page:
    * I can select a default version of different instrument types from a list.
    * I can alter parameters of the instrument.
    * I can upload samples if using the sampler instrument.
    * I can name my new instrument.

### Viewing instruments

* As a logged in user, I want to be able to view all instruments that I have created and saved.
  * When I'm on the `/profile` page or `/songs/:id` page and pick an instrument for a track:
    * I can view a list of all my instruments ordered by most recently saved, with "Edit" and "Delete" buttons next to the name of each instrument.

* As a logged in user, I want to be able to select an instrument to edit by clicking on it.
  * When I'm on the `/instruments/:id` page:
    * I can change the instrument title, type, and parameters.
    * If using a sampler, I can upload a new sample to replace the sample I was using previously.

### Updating instruments

* As a logged in user, I want to be able to save changes I make to an instrument.
  * When I'm on the `/instruments/:id` page and click "Save", changes are saved for:
    * Instrument name
    * Instrument type
    * Instrument parameters
    * Sample selection (if using sampler)

### Deleting instruments

* As a logged in user, I want to be able to delete my instruments by clicking a "Delete" button associated with the instrument.
  * When I'm on the `/songs/:id` or `/instruments/:id` page:
    * I can click "Delete" to permanently delete an instrument I have saved.
    * I want the instrument and all of its data to be removed from my list of saved instruments.