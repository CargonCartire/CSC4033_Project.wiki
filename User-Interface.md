## Health Bar
When one of the dog's stats is completely full or empty, the dog's health will slowly drain. If the health reaches 0%, the dog will be dead. Health will slowly regenerate when all of the dog's stats are in the healthy range.

## Affinity Display
Unlike the other bars and stats, the affinity bar is unique to each user, and represents how well the user has been taking care of the dog. This value will be used for the leaderboard. The bar will increase if the user increases one of the stats without driving the stats out of the healthy range. If the user drives a stat out of the healthy range, the affinity will decrease.

## Dog Name and Age
This portion shows an overall picture of how well the community has been playing the game. The dog's name: Techie [number] shows which iteration of the dog the community is on. If this number is high, it means the community has not been taking care of the dogs. The age of the dog is displayed in days, and the stats of the given dog will drain faster as the dog ages.

## Dog Image
The dog's image shows its overall state. There is an image for the dog when it has all healthy stats, unhealthy stats, or an out of range stat (death). Additionally, when a user presses one of the stat buttons, an associated picture will appear for a short amount of time to show the user that their input worked.

## Leaderboard

This function connects to the cloud and pulls information from User_Info_Table to determine the Users name and affinity points acquired from taking care of the Bulldog

### AWS Connection

To pull data from the User_Info_Table located in the DynamoDB database requires the use of other AWS systems, which was decided to be "API Gateway" and "Lambda function", as well as "Amplify" to be able to run the page locally. Lambda function allows for code written by developers to directly interact with the data and save these data points in a hash-table that temporarily stores the Username and Affinity points.

### Lambda Function

This function of AWS allows for our code to directly manipulate the data within DynamoDB, there are 3 event functions within the database "leaderboard-java", "dynamodb-auth-api", and "bulldog_state". within each of those events contains code that accomplishes what each of the titles represent. 

### leaderboard-java

within the lambda function leaderboard-java acts to function as the way to connect the data from database data to the leaderboard of the game, the code for this creates a hash map of the username and affinity value as stated above, this the compares the values of each of the values and returns a sorted list of these pairs and displays this on the game.

## Stat Bars
A stat increases by 10% when its associated button is pressed. All other stats decrease by 2%.

### Implementation

## New Dog Button
When the dog dies, the only way that a user can interact with him is by using the new dog button. This will create a new dog in its default state.