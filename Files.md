# Frontend Files
## index.html
This file creates the login page. Users submit their email and password and it is sent to the backend with POST. Users are sent to the dashboard from here. This file is styled by style.css.

## signup.html
This file creates the signup page for users to create their accounts. Users submit email, username, and password. Password has simple validation here before all the info is sent to the backend with POST. Users are sent to the dashboard from here. This file is styled by style.css.

## dashboard.html
This file creates the start page after the user has logged in/registered. It shows the user's current affinity and prompts them to start the game or logout. If the user starts the game, they are sent to the main game screen, or back to the login screen if they log out. This file is styled by style.css.

## style.css
This file provides all of the styling to index.html, signup.html, and dashboard.html. Notably, this file does not provide styling to bulldog.html.

## bulldog.html
This file creates the main gameplay screen. It shows the gameplay features: stat bars and buttons, the dog image, the leaderboard, the health bar, and the affinity display. This file is styled by bulldogbundle.css.

## bulldogbundle.css
This file provides all of the styling to only bulldog.html.

## bulldogbundle.js
This handles the behavior of the game that is visible from the browser. It connects the html to the backend. 
### Functions
* renderBulldog(): Updates the state of everything on the game screen (health, affinity, button pressability, etc.)
* syncGame(): Gets the shared game state from the backend or sends a user action to the backend.
* pollGame(): Regularly calls syncGame to keep state shared.
* showTemporaryImage(): Switches dog image to relevant stat increase image. This is client-side only to prevent image chaos.
* renderLeaderboard(): Takes leaderboard from backend and displays it.
* dogDeath(): Switches dog to death image, disables stat buttons, and creates new dog button.
* sendPresence(): Notifies the backend that a user is online. Used to track concurrent player count.

# Backend Files
## presence-metric.js
The point of the file is track the number of concurrent users on "Feed Yo Bulldog"

While a user has the game open, the browser sends periodic requests to /api/presence. The api identifies the logged in user and updates the lastSeen timestamp in DynamoDB. Each account has one record, so opening multiple tabs is seen as one player. EventBridge triggers Lambda once a minute. The function scans the DyanmoDB table configured by PRESENCE_TABLE and counts whose last request was within the past 2 minutes. Lambda publishes the total amount of concurrent players to the ConcurrentPlayers metric in the BulldogGame CloudWatch Dashboard.

## server.js
The server.js file is used for the back end for the actual game. It manages player accounts and sessions. Records when signed-in players have the game open, and serves the game's pages and assests. It exports the game as an AWS Lambda handler using serverless-http.

1. POST /api/signup
Validates the signup form, hashes the passwords with bcrypt, creates the account in DB with 0 affinity and signs the player in

2. POST /api/login
Checks the password, starts a session, and returns the player's username and affinity points

3. GET /api/me
Verifies the session and reads the player's current profile and affinity points from the User_Info_Table in DynamoDB

4. POST /api/logout
Clears the browser's session cookie

When the game sends a request to POST /api/presence, server.js verfies the session and updates the account's lastSeen timestamp in DynamoDB.

## shared-game.js
this file makes sure that every user taking care of the same dog, and that the dog keeps updating when everyone is off.

1. GET /api/game
Advances the game to the current server time and returns the shared dog, state version, and signed-in player's affinity points

2. POST /api/game/action
Applies a care action (food, water, bath, or sleep) or starts a new dog with newDog after the current dog dies.
