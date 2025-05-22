# Flowcharts #

## Main Menu ##
![image](https://github.com/user-attachments/assets/393c6c2f-1911-4178-952a-e81e2c8cf9b7)

## Pause Menu ##
![image](https://github.com/user-attachments/assets/b548ebe6-863b-4b7f-8702-86ca745b51c3)

## Options Menu ##
![Flowchart (3)](https://github.com/user-attachments/assets/93ad97bc-e12b-4cd1-b745-8b7c572c4b83)

## Movement ##
![Flowchart (4)](https://github.com/user-attachments/assets/e26419ef-dc37-4fcc-ae25-2621392d0860)

## Enemy AI ##
![image](https://github.com/user-attachments/assets/0a8a168b-2864-4b8c-8718-19634ec15546)


# Pseudocode # 

## Main Menu ##
- The player launches the game
- The main menu screen appears
- the player can choose three options: Play, Options or Exit
- When the player presses play, it loads the game scene and allows the player to play the game
- If they choose the options menu, it will load the canvas for the options screen and load the settings options available
- If the player does not want to play the game, they can press exit which will close the whole game down

## Pause Menu ##
- The player wants to pause the game
- They press the P button, which freezes the game and loads the pause menu canvas
- They are met with three buttons: Resume, Options and Return to Main Menu
- If the player wants to keep playing, they left click on the resume button which will deactivate the pause menu canvas and unfreeze the game
- However, if the player wants to return to the main menu, they can press return to main menu and it will close the game scene and open the main menu scene instead

## Options Menu ##
- The player wants to change some options
- They open the options menu screen and are met with the different option choices available: Resolution, Fullscreen mode and Graphics
- The player wants to change the graphics settings to low
- They click on the dropdown for the graphics option and it shows a bunch of different quality levels
- Low quality is chosen and the game is now in low quality mode until they decide to change it again
- if they want to change the resolution, they can click the dropdown and loads of different resolutions will appear on the screen
- they can go from 4k to the lowest resolution which is 320 x 240
- The fullscreen mode will be an on and off toggle

## Movement ##
- When the player presses the w key, they start to move forwards on the z axis
- If they press the S key, A key or D key, they will either go backwards(S), left(A) or right(D)
- They also have the option for sprinting and crouching, which will be left shift for the sprinting and left control for the crouching
- The sprint will double the speed of the movement speed that will be set
- The crouch key will half the size of the players capsule and the camera will follow in suit

## Enemy AI ## 
- The enemies will patrol around a nav mesh on set waypoints
- if the player comes into view of their raycast, they will change to a chase state and start chasing the player
- if the player goes behind the wall, then the raycast will cut off and the enemy will lose sight of the player and go back to patrolling
- The enemy can attack if they are in range, but cannot attack and will only chase if they are not within a set range