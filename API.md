# RedditBot API

# User(object)

## Methods

	User(self, username, password)

Initialises a new user object, associated with a user's username and password.

	karma(self)

**Type: int**

Returns a user's karma points.

## Properties

	username

**Type: str**

A username for the user

	password

**Type: str**

A password for the user

	logged_in

**Type: bool**

A bool that shows if the user is logged in or not

	client

**Type: requests.session()?**

Stores the session and is handling the cookies :D

# Login(object)

## Methods

	Login(self, user)

On initialise it will try to login with the user's user credentials.

## Properties

None for the moment