## Login Page
The login page backend is ran using three AWS apps. 
Dynamo DB- Used to store username, email, password, and affinity. The login page accesses the db and checks for the email and password. The signup page creates an entry with the given email, username and password. The created entry's affinity points is set to zero automatically. 

API Gateway- The login and signup page uses API gateway to actually communicate to the db, so that the login in page can actually call on data

Lambda- The Lambda Function is used to let the login page actually communicate to API Gateway when data needs to added or pulled.

### Save State
The save state of the dog also uses the same three AWS apps (Dynamo DB, API Gateway, and Lambda).
Dynamo DB- The game loads the current current status of the dog from the db, and updates the db with updated stats when an actions happens

API Gateway- Same as the login page, API Gateway lets the game communicate to the db.

Lambda- Same as login, lets the game actually communicate to API Gateway


