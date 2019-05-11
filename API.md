## **SuperHeroes API**

**Create an user:**

`curl -H "Content-Type: application/json" -X POST -d '{"nickname":<nickname>}' 'http://localhost:8080/superheroes/users'`

**Get a bundle of cards:**

`curl 'localhost:8080/superheroes/cards?user_id=<user_id>&quantity=<value>'`

**Get user's available cards:**

`curl 'localhost:8080/superheroes/users/<user_id>/available_cards'`

**Create a team for user:**

`curl -H "Content-Type: application/json" -X POST -d '{"superheroes":[<superhero_id>...]}' 'localhost:8080/superheroes/users/<user_id>/team'`

**Get a team:**

`curl 'localhost:8080/superheroes/teams/<team_id>'`

**Start a fight:** 

First at all you need to create 2 users with their corresponding teams.

`curl -H "Content-Type: application/json" -X POST -d '{"user_id": <user_id>, "geolocation": {"latitude":<latitude>, "amplitude": <amplitude>}, "timestamp": <timestamp>}' 'localhost:8080/superheroes/fight'`

