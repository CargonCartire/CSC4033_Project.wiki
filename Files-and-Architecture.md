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

# Backend Files
## bulldogbundle.js

## presence-metric.js

## server.js

## shared-game.js