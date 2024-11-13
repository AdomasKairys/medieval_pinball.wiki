# Known issues

* Game is not balanced, some areas of the map actively interfere with gameplay. Fix: change map layout
* No indication on breakable objects health state

# Test cases

1. Test for launching the game

|Preconditions|Steps|Expected result|
| ----------- | ----------- | ---------------------------- |
|None|Launch build|Game opens with main menu|


2. Test for starting the game

|Preconditions|Steps|Expected result|
| ----------- | ----------- | ---------------------------- |
|Launch build|Press start button<br>Wait for the game to load|Game starts|


3. Tests launching the ball

|Preconditions|Steps|Expected result|
| ----------- | ----------- | ----------- |
|Start the game|Press and hold down arrow|Cannon plunger shrinks <br> Pinball goes down|

|Preconditions|Steps|Expected result|
| ----------- | ----------- | ----------- |
|Prime the plunger|Release down arrow|Cannon plunger resets to original possition <br> Pinball gets launched|


4. Tests for activating flippers

|Preconditions|Steps|Expected result|
| ----------- | ----------- | ----------- |
|Launch pinball|Press left arrow|Left flipper rotates up|

|Preconditions|Steps|Expected result|
| ----------- | ----------- | ----------- |
|Launch pinball|Press right arrow|Right flipper rotates up|


5. Test bumper functionality

|Preconditions|Steps|Expected result|
| ----------- | ----------- | ----------- |
|Launch pinball|Wait for the pinball to collide with bumper|Pinball bounces off the bumper<br>Score increases|


6. Test breakable object functionality

|Preconditions|Steps|Expected result|
| ----------- | ----------- | ----------- |
|Launch pinball|Wait for the pinball to collide with breakable wall three times|Pinball bounces off the walls<br>Third time destroys the wall<br>Score increases|


7. Test collectable object functionality

|Preconditions|Steps|Expected result|
| ----------- | ----------- | ----------- |
|Launch pinball<br>Destroy breakable wall|Wait for the pinball to collide with collectable object|Pinball passes through the object<br>Object plays an animation<br>Score increases|


8. Test game over state and score saving

|Preconditions|Steps|Expected result|
| ----------- | ----------- | ----------- |
|Launch pinball|Let pinball fall into the pit|Pinball respawns at the starting position<br>Score resets|

|Preconditions|Steps|Expected result|
| ----------- | ----------- | ----------- |
|Launch pinball<br>Achieve high score|Let pinball fall into the pit|High score gets saved and is updated on screen|