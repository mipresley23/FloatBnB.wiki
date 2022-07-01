# FloatBnb uses the following Routes on the Frontend

## /

* Splash/Home page 

* ### /signup

** Signup form page

## /api
* prefix to all following routes

* ### /users
>  *  Shows a list of all currently signup users

* ### /users/userId
> *  displays a particular user's profile page

* ### /spots
> * displays all currently available spots and their prices
> * logged in users can also add a spot from this page

* ### /spots/spotId
> * displays a spot info page listing detail about each spot
> * logged in users can also click a button that brings up a form to book the spot
> * logged in users that are also the spots creator have the options to edit or delete the spot

* ### /bookings
> * displays a list of all current bookings

* ### /marinas
> * displays a list of all marinas