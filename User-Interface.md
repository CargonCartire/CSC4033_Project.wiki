## Overview
These UI elements exist in bulldog.html, are styled by bulldogbundle.css, and function from bulldogbundle.js. Every element of the UI is shared across every user, so they can all see the same health value or food stat value, for example. Only the affinity score is specific to each individual user.

## Dashboard
The Dashboard button brings the user to the page in dashboard.html. This lets the user see their current affinity, enter the game, or log out.

## Health Bar
When one of the dog's stats is in the danger zone, the dog's health will slowly drain. If the health reaches 0%, the dog dies. Health slowly regenerates when no stats are in the danger zone.

## Affinity Display
Unlike the other bars and stats, the affinity display is unique to each user. This value is used for the leaderboard. 

### Affinity Rewards and Punishments
Affinity reward or punishment is given for the direct effects of a button press:
* +20 by default
* -20 for causing a normal stat to become yellow
* -40 for causing a yellow stat to become red
* -100 for causing red stat to enter danger zone
* -10 for causing a non-blue stat to become farther from normal (further from 50%)
* +10 for improving a stat condition (red to yellow etc.), any penalties for this stat are waived

The affinity reward/punishment is calculated for all 4 stats per button press.

## Dog Name and Age
This section says "Techie [X] ([Y] Years Old)" where X is the number of the dog and Y is its current age. The dog's number increases by 1 when the new dog button is pressed after the dog dies. The dog's age increases every 5 minutes.

### Age Affecting Stats
Every time the dog's age increases, the drain rate of every stat is increased by 50%, to a maximum of 200% at age 4. Additionally, the maximum stat values increase by 15% every time the dog ages. This max stat increase is not capped, and will increase indefinitely. The advance() function in bulldogbundle.js handles this.

## Dog Image
The dog's image is defaulted to dawghappy.png. The picture will change depending on the state of the dog. When the dog has at least one stat that isn't in the healthy range, the picture is switched to dawgsad.png. If the dog is dead, the image is switched to dawgdeath.png.

### Stat-related Images
When a stat button is pressed, the image switches to the relevant image (dawgeat.png, dawgsleep.png, dawgbath.png, dawgsleep.png) for 1 second before switching the image back to one of the default state images. This image change is client-side only or else it would be too chaotic seeing the dog rapidly flip between images. dawgdeath.png always has priority over a stat image. 

## Leaderboard

This function connects to the cloud and pulls information from User_Info_Table to determine the Users name and affinity points acquired from taking care of the Bulldog

### AWS Connection

To pull data from the User_Info_Table located in the DynamoDB database requires the use of other AWS systems, which was decided to be "API Gateway" and "Lambda function", as well as "Amplify" to be able to run the page locally. Lambda function allows for code written by developers to directly interact with the data and save these data points in a hash-table that temporarily stores the Username and Affinity points.

### Lambda Function

This function of AWS allows for our code to directly manipulate the data within DynamoDB, there are 3 event functions within the database "leaderboard-java", "dynamodb-auth-api", and "bulldog_state". within each of those events contains code that accomplishes what each of the titles represent. Lambda looks or an event that triggers code uploaded to it, for the bulldogs internal stats all values are in bulldog_state, such as when someone signs into the game dynamodb-auth-api will be called to handle such information

### leaderboard-java

within the lambda function leaderboard-java acts to function as the way to connect the data from database data to the leaderboard of the game, the code for this creates a hash map of the username and affinity value as stated above, this then compares the values of each of the values and returns a sorted list of these pairs and displays this on the game.

## Stat Bars
Each stat is its own separate value, with a minimum value of 0 and a starting maximum value of 100 (the maximum will increase as the dog ages). Pressing one of the stat increase buttons adds 10 to the stat, disables the buttons for the user for 1 second, and switches the dog image for 1 second. Stats drain 2 points every 6 seconds, or 1 point if the stat is below 20%. 

### Stat Levels
When a stat is between 25% and 75%, the stat is at a normal range. If the stat is 10% or less outside of the normal range, the stat turns yellow. If the stat is outside of yellow range but still between 0% and 100%, the stat turns red. If the stat is at 0% or 100%, the stat is in the danger zone and health will drain.

### Stat Interactions
When a stat button is pressed, it also effects the other stats:
* The Food button drains Water and Sleep
* The Water button drains Bath and Sleep
* The Bath button drains Food and Sleep
* The Sleep button drains Food, Water, and Sleep

The buttons drain the same amount that would be drained every 6 seconds normally.

## New Dog Button
When the dog dies (see the Bulldog State section), the New Dog button will appear under the dog image. When this button is pressed, the dog's number will increment by 1, the dog's age will reset to 0, and the stats will be set to their default values. While the New Dog button is showing, the user will not be able to press any of the stat buttons.