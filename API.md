## **SuperHeroes API**

Create an user:

`curl -H "Content-Type: application/json" -X POST -d '{"nickname":<nickname>}' http://localhost:8080/superheroes/users`

Gen a bundle of cards:

`curl 'localhost:8080/superheroes/cards?user_id=<user_id>&quantity=<value>'`

Get user's available cards:

`curl 'localhost:8080/superheroes/users/<user_id>/available_cards'`

