## Health Bar
When one of the dog's stats is completely full or empty, the dog's health will slowly drain. If the health reaches 0%, the dog will be dead. Health will slowly regenerate when all of the dog's stats are in the healthy range.

### Implementation
The bar is only cosmetic at this point and stays at its default value.

## Affinity Bar
[Currently the affinity bar does nothing] Unlike the other bars and stats, the affinity bar is unique to each user, and represents how well the user has been taking care of the dog. This value will be used for the leaderboard. The bar will increase if the user increases one of the stats without driving the stats out of the healthy range. If the user drives a stat out of the healthy range, the affinity will decrease.

### Implementation
The bar is only cosmetic at this point and stays at its default value.

## Dog Name and Age
This portion shows an overall picture of how well the community has been playing the game. The dog's name: Techie [number] shows which iteration of the dog the community is on. If this number is high, it means the community has not been taking care of the dogs. The age of the dog is displayed in days, and the stats of the given dog will drain faster as the dog ages.

### Implementation
The name and age are tied to object variables in bulldogbundle.js. The startGame(num) function sets the dog number to the num argument, which is defaulted to 1. When the new dog button is pressed, it calls dogDeath().

`function dogDeath() {
    startGame(bulldog.num + 1);
}`

## Dog Image
The dog's image shows its overall state. There is an image for the dog when it has all healthy stats, unhealthy stats, or an out of range stat (death). Additionally, when a user presses one of the stat buttons, an associated picture will appear for a short amount of time to show the user that their input worked.

### Implementation
The variable dogImage is set to the image to be used. At the end of the renderBulldog() function, a series of if-statements set dogImage to the appropriate image based on the dog's state.

`if(bulldog.isDead){
        dogImage.src = 'images/dawgdeath.png';
        newDogButton.style.display = 'block';
    } else if(bulldog.isSick){
        dogImage.src = 'images/dawgsad.png';
        newDogButton.style.display = 'none';
    } else {
        dogImage.src = 'images/dawghappy.png';
        newDogButton.style.display = 'none';
    }`

## Leaderboard
[The leaderboard is not yet implemented] The leaderboard ranks every user by their affinity score.

### Implementation

## Food Stat
Blah blah blah this is the food stat

### Implementation

## Water Stat
Blah blah blah this is the water stat

### Implementation

## Bath Stat
Blah blah blah this is the bath stat

### Implementation

## Sleep Stat
Blah blah blah this is the sleep stat

### Implementation

## New Dog Button
When the dog dies, the only way that a user can interact with him is by using the new dog button. This will create a new dog in its default state.

### Implementation