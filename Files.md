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
### Functions:
* renderBulldog(): Updates the state of everything on the game screen (health, affinity, button pressability, etc.)
* syncGame(): Gets the shared game state from the backend or sends a user action to the backend.
* pollGame(): Regularly calls syncGame to keep state shared.
* showTemporaryImage(): Switches dog image to relevant stat increase image. This is client-side only to prevent image chaos.
* renderLeaderboard(): Takes leaderboard from backend and displays it.
* dogDeath(): Switches dog to death image, disables stat buttons, and creates new dog button.
* sendPresence(): Notifies the backend that a user is online. Used to track concurrent player count.

# Backend Files
## presence-metric.js

## server.js

## shared-game.js