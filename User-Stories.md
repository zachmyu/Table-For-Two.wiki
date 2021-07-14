# User Stories

## Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website. 
	* When I’m on the /signup page:
	* I would like the website to log me in upon successful completion of the sign-up form
		* So that I can seamlessly access the site’s functionality 
	* When I enter invalid data on the sign-up form:
		* I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password). 
		    * So that I can try again without need to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
	* When I’m on the /login page:
		* I would like to be able to enter my email and password on a clearly laid out form
		* I would like the website to log me in upon successful completion of the log-in form.
			* So that I can seamlessly access the site’s functionality
	* When I enter invalid data on the log-in form:
		* I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in
    * When I’m on either the /signup or /login pages:
        * I can click on a Demo User button to log me in and allow me access as a normal user 
            * So that I can test the site’s features and functionality without needing to stop and enter credentials 

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
	* While on any page of the site:
		* I can log out of my account and be redirected to a page 
displaying recent stories.
	        * So that I can easily log out to keep my information 
secure.

## Create and Search Restaurants

### Create Restaurants
 * As a logged in user, I want to be able to post new Restaurants.
	* When I’m on the /new-Restaurants page:
		* I can write and submit a new Restaurant
			* So that I can share my Restaurants with other foodies
			
### Viewing Restaurants
* As a logged in or logged out user, I want to be able to view a variety of random Restaurants on multiple carousels
	* When I’m on the / (root path) page:
		* I can view the titles of fifteen featured Restaurants
			* So that I can find a restaurant that I can click into and view
* As a logged in user, I want to be able to view restaurants that I have created
	* When I’m on the /myRestaurants page:
		* I can view a collection of titles of the restaurants I have added
			* So that I can click into these restaurants and edit them through the updating restaurant function
			
### Updating Restaurants
* As a logged in user, I want to be able to edit my restaurants by clicking an Edit button associated with the restaurant anywhere that restaurant appears.
	* When I’m on the /restaurant, /restaurant/:id, or /users/:id/restaurants pages:
		* I can click “Edit” to make permanent changes to restaurants I have posted
			* So that I can fix any errors I make on my restaurants
			
### Deleting Restaurants
* As a logged in user, I want to be able to delete my restaurants by clicking a Delete button associated with the restaurant anywhere that restaurant appears


## Booking Reservations

### Create a Reservations
* As a logged in user, I want to be able to book a reservation at any restaurant that has openings.
	* When I’m on the /new-reservations page:
		* I can submit a reservation to a restaurant that has an opening on a specific date and time
			* So that I can enjoy yummy foods
### Viewing Reservations
* As a logged in user, I want to be able to view all my current and previous reservations
		

### Updating Reservations
* As a logged in user, I want to be able to edit my reservations by clicking an Edit button associated with a Reservations I booked.
	* When I’m on the /restaurant/reservations, /restaurant/:id/reservations, or /users/:id/restaurant/reservations pages:
		* I can click “Edit” to make permanent changes to my reservations
			* So that I can fix any edit the reservations in regards to amount of people, date, or time
### Deleting Reservations
* As a logged in user, I want to be able to delete my reservations by clicking a Delete button associated with the reservation I booked


## Ratings/reviews of Restaurants

### Create Review
* As a logged in user, I want to be able to review restaurants I have been to.
	* When I’m on the /restaurant/new-review page:
		* I can write and submit a review on a restaurant I have been to
			* So that I can share my dining experience and rating of a restaurant
### Viewing Reviews
* As a logged in or logged out user, I want to be able to view all reviews
	
* When I’m on the /(restaurant) page:
	* I can scroll to the bottom of the page and click a reviews icon
    	* So that I can view reviews other users made on the restaurant

### Updating Reviews
* As a logged in user, I want to be able to edit my reviews by clicking an Edit button associated with a restaurant I reviewed
	* When I’m on the /restaurant/reviews, /restaurants/:id/reviews, or /users/:id/restaurant/reviews pages:
		* I can click “Edit” to make permanent changes to my reviews on restaurants
			* So that I can fix any errors I make in my reviews
### Deleting Reviews
* As a logged in user, I want to be able to delete my reviews by clicking a Delete button associated with the review I made on a specific restaurant

