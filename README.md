# in-class-activities
## Devlogs
### W1

The camera doesn't follow the cat.
[itchio link](https://siyan-wu.itch.io/week1-activity)




### W2
Create future Devlog sub-headers with the three # symbols, then write your Devlogs below them.
1. Why are the r, g, and b variables floats instead of ints, bools, or strings?
Unity’s Color uses values between 0.0 and 1.0 for red, green, blue channels. Float can store decimal numbers. Int only holds whole numbers, bool is only true/false, and string stores text. So float is required for RGB color values.

2. Why is the _bounce variable an int instead of a float, bool, or string?
Bounce counts how many whole times the ball hits the wall. You cannot have partial bounces like 2.5 bounces. Int stores whole numbers, which is perfect for counting. Float is for decimals, bool is true/false, string is text.

3. The error you got after Step 4 of Part 2 told you something useful about why that line of code was broken - what was it?
The error showed a type mismatch. C# does not allow assigning a value of one data type into a variable of another incompatible type. This teaches us variables must match their data type.
[itchio link](https://siyan-wu.itch.io/w2-in-class-activities)

### W3

### Activity 1

1. GetResponse

Parameters: int friendship level, bool knowsSecret
Return Type: string
The method uses friendship level and whether the player knows the secret. It returns a text response.

2. SetLightDimness

Parameter: float santyLevel
Return Type: viod
The method uses the player's sanity level to change the light brightness. It does not return anything.

3. DidPlayerHitBeat

Parameter: float pressTime
Return Type: bool
The method checks when the player presses the key. It returns true or false.

### Activity 2

A class is like a coffee machine blueprint. 
A Component is like a real coffee machine made from the blueprint. Member variables are settings like temperature and coffee size. Methods are actions like making coffee and heating water. Different coffee machines can use the same design but have different settings.

### Activity 3

The balls get extremely bright because their color is multiplied by 1.5 when they bounce at a certain speed. 
Every time this happens, the color values increase again. After many bounces, the values become very high, making the balls look extremely bright, especially in the Scene view. 

### W4

### Question 1

We added a Capsule Collider to the cat, a Sphere Collider to the soccer ball, and a Box Collider to the goal. We used Rigidbodies on the cat and soccer ball so they could interact with physics. We checked Is Trigger on the goal so the ball could pass through it and detect a goal. 

### Question 2

My game did not work correctly at first because I had some coding errors. I had an extra bracket and made mistakes with variable names and capitalization. I fixed these errors in SoccerBall.cs and checked my code again.


### W5

### Activity 1

Part 1: Planning

1. Member Variables

The DeerW5 class needs a public Transform variable called target and a private NavMeshAgent variable called agent. The target stores the GameObject the deer will move toward, and the agent controls its movement.

2. Methods

I used the Start() method provided by Unity. I also used GetComponent<NavMeshAgent>() to get the NavMeshAgent component.

3. Method Functions

The Start() method gets the NavMeshAgent component and uses SetDestination() to make the deer move toward the target’s position.

Part 1: Implementation

I created the DeerW5 script and attached it to the Deer GameObject. I selected Mushroom_red as the target in the Inspector. After running the game, the deer successfully moved toward the red mushroom.

Part 2: Cat Movement

Step 1

I added movement code to the CatW5 script. I used Input.GetAxis("Vertical") and Vector3.forward to control the cat with W and S. I used transform.Translate() to move the cat and Time.deltaTime to keep the movement speed consistent.

Step 2

I used an if statement and _flipWSControls to reverse the movement direction. When I checked Flip WS Controls in the Inspector, W moved the cat backward and S moved it forward.

Problems and Solutions

At first, the cat did not move because the movement code was missing. I added the code and tested it again. The cat then moved correctly. I learned how to use NavMeshAgent to move a character automatically and how to use Vector3 and keyboard input to control movement. I also learned how to reverse movement using an if statement. 



### W7

### Activity 1: Class Resource Guide

1. My Category

My assigned category was Other Tools.

2. Google Doc

Google Doc Link: https://docs.google.com/document/d/1ZtUXbaq48lSscmZFjwwkLhq-6Y2Undi4IIagxdTtJH4/edit?usp=sharing





### Activity 2: Pair Programming


Part 1: Planning

1. Goal

We planned to create a BatW6 script to make the bats chase the cat.

2. Member Variables

Speed: Controls how fast the bat moves.
Cat Transform: Stores the cat’s position.
Boolean: Checks if the bat should chase the cat.

3. Methods

Start(): Starts chasing for testing.

Update(): Moves the bat toward the cat.

StartChasing(): Makes the bat start chasing.

StopChasing(): Makes the bat stop chasing.

The StartChasing() and StopChasing() methods need to be public so BatManager can use them.

4. Coding Plan

1. Create a BatW6 script.
2. Add it to all bat GameObjects.
3. Make the speed adjustable in the Inspector.
4. Use Update() to move the bats toward the cat.
5. Create methods to start and stop chasing.
6. Use Start() to test the chasing behavior. 



Part 2: Final Changes

1. Changes

Remove Start() after testing so the bats do not chase the cat automatically when the game starts.

2. Pair Programming

We planned the code with a partner. One person would write the code, and the other would check it and give suggestions.

3. What I Learned

I learned how to use variables and methods to control GameObjects. I also learned how to plan code with a partner.







### W8

### Activity 1

### Step 1: Rotation

I used `transform.Rotate()` to make the Muskrat turn left and right using the A and D keys.

### Step 2: Movement

The original code used `Vector3.forward`, which always moves the Muskrat in the same world direction. I changed it to `transform.forward` so the Muskrat moves in the direction it is facing.

### Step 3: Bubble Movement

I used `transform.RotateAround()` to make the Muskrat move around the bubble. The Muskrat can now move and turn on the bubble.

### Step 4: Ground Animation

I used the `running` and `flying` parameters to control the animations. The Muskrat plays Idle when standing still, Running when moving, and Flying when jumping.

### Step 5: Bubble Animation

I set `flying` to false while the Muskrat is on a bubble. It plays Running when moving and Idle when standing still.

### Problems and Solutions

The Muskrat was falling over when turning. I fixed this by enabling Freeze Rotation X and Z in the Rigidbody Constraints.

### What I learned

I learned how to use different movement directions, control rotation, and switch animations using Animator parameters.




## W9

### Activity 1

I decided to work on the 2D final because I wanted to design a small game with my own art style. I made a diagram to organize the main parts of the game, including the cat, items, platforms, game controller, and UI. Making this diagram helped me understand how these parts connect and gave me a clearer idea of where to start.

Google Drawing Link: https://docs.google.com/drawings/d/1q0GJiuTV7HxDcDbSFntUiwsu2g5rPcAsikqpb046tMw/edit?usp=sharing

### Activity 2

- I reviewed the requirements for the 2D Final.
- I planned the main game systems.
- I prepared the structure for my final project.




## W10

### Activity 1

I updated my breakdown drawing from last week to include the item rarity system. I added an enum called ItemRarity with three categories: Common, Uncommon, and Rare. Each kickable item can have its own rarity, which can be assigned in the Inspector. The GameController checks the rarity of each kicked item, updates the corresponding points, and sends the updated points to the HUD.

Google Drawing Link: https://docs.google.com/drawings/d/1q0GJiuTV7HxDcDbSFntUiwsu2g5rPcAsikqpb046tMw/edit?usp=sharing



### Activity 2

1. Added an ItemRarity enum with three categories: Common, Uncommon, and Rare.
2. Updated the Kickable and GameController scripts to track points based on item rarity.
3. Created three text elements in the HUD to display points for each rarity.
4. Tested the scoring system and confirmed that the points and checklist updated correctly when items were kicked.
5. Tested the countdown timer and confirmed that the player stopped moving when the time reached zero.
Next Steps


## Open-Source Assets
### W1
- Animals: https://assetstore.unity.com/packages/3d/characters/animals/animals-free-animated-low-poly-3d-models-260727 
- Low-poly environment: https://assetstore.unity.com/packages/3d/environments/landscapes/low-poly-simple-nature-pack-162153 

