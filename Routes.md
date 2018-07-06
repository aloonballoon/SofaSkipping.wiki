Backend Routes
----------------------------------
HTML
- GET / StaticPagesController#root

USERS
* GET /api/people/:id - return user information, including username, email, home location, age, bio, etc
* POST /api/people - sign up page
 
SESSION
* POST /api/session - login
* DELETE /api/session -logout

REVIEWS
* POST /api/reviews/ - create a review for a person/couch
* PATCH /api/reviews/:id - update a review of review id matching the wildcard id
* DELETE /api/reviews/:id - delete a review of review id matching the wildcard id

BOOKINGS
* GET /api/bookings/:booking_id -show a specific booking
* POST /api/bookings/ -create a booking
* GET /api/bookings/ -return index of bookings for current user
* PATCH /api/bookings/:booking_id - update booking with wildcard id
* DELETE /api/bookings/:booking_id - delete booking with wildcard id

[locations and languages do not any routes because they will have already been seeded into the database and are only referenced by other tables]


Frontend Routes
---------------------------------------------
- / -splash page
- /dashboard -user profile page
- /place/:place_id -location show page
- /people/:person_id -user show page (including own page, separate from dashboard)
- /people/location/:location_id - index of users at specific location
- /members -users index page based on name search result

[sign in and sign up are pop up elements]


