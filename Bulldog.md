The bulldog has three main conditions that are dictated by the stats: Happy, Sick, and Dead.

## Happy
When all of the bulldog's stats are between 15% and 85%, exclusive, the bulldog is happy. This is the default state that the bulldog starts in when it is born. This is the default condition of the of the bulldog with no stats too high or too low. When in a happy state, the bulldog's health increases and affinity can be gained. This condition is shown through dawghappy.png and all stat bars being blue.

## Sick
This condition indicates when a stat is too high or too low. When any of the bulldog's stats are below 16% or above 84%, the stats enter a danger stat and set the bulldog's condition to sick. Before entering a danger state, the bar turns yellow to indicate to the user that the stat is close to entering the danger zone. The sick level of the dog increases up to 4 based on how many stats reach the danger state.

<img width="420" height="358" alt="image" src="https://github.com/user-attachments/assets/b00a800b-e638-4da9-b694-bcf9a6cf764c" />

Sick checking in bulldogbundle.js. Based on the sick level, the dog's health will decrease by that level until the health is 0 or the stats are out of the danger zone. This is indicated to the user with a red bar for the respective stat and dawgsad.png being displayed.

## Dead
When the sick bulldog loses all it's health, the state of bulldog is changed to dead. When dead, the user can no longer interact with the bulldog using the stat buttons. The only thing the user can do it press the "new bulldog" button to create a new instance of the bulldog. This new bulldog is set to the starting happy state, and the number, "Techie X" is iterated up to show how many bulldogs the userbase has gone through. dawgdeath.png is shown for this state.

<img width="194" height="125" alt="image" src="https://github.com/user-attachments/assets/a79bef73-d5a7-4400-b85c-35fd65b1893a" />

Death detection in bulldogbundle.js

## Stats and other Variables
The bulldog has 4 stats: Food, water, bath, and sleep as shown in the image below.

<img width="197" height="286" alt="image" src="https://github.com/user-attachments/assets/b7b7e8d4-6732-4c45-b2ff-575eadb69369" />

The default when starting the game is 50 for all stats. The maximum value the stats can hold is 100. The stats of this change when the age is updated for the dog.

<img width="394" height="122" alt="image" src="https://github.com/user-attachments/assets/e0193f2e-30e1-4a8b-bb31-a995e8968cd2" />

Health drain in bulldogbundle.js. A passive drain on the stats ticks at them once every 6 seconds.

<img width="547" height="588" alt="image" src="https://github.com/user-attachments/assets/0c8da95d-55e1-4f76-9650-98a688904bfc" />

The stats of the bulldog are created with a cost/benefit model in mind. The idea was to make players play smart about which stats get incremented based on the others. When a player clicks on a stat, it increases that stat by 10. Based which stat is incremented, other stats will be drained. Below is a table on the stats: affected
| Stat | Affected |
| --- | --- |
| food | sleep, water |
| water | sleep, bath |
| bath | food and water |
| sleep | all other stats | 

A stat that is decreased through this function will drain by 2 if the stat is not in the warning/danger range, but if it is, it will decrement by only 1.

<img width="239" height="184" alt="image" src="https://github.com/user-attachments/assets/1182bcfa-92a3-4567-8f84-69880eca488f" />

To add challenge to the game, the dog's needs and drain are incremented with the age. The needs increase by 15% and the passive drain by 50% every time the dog ages up. A cap is set on the stat drain to make sure that the drain does not outpace the increment of the stats
