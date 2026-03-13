Retro Snake – Android Game
Retro Snake is a simple Android arcade game inspired by the classic Snake game. The player controls a snake that moves around the game board collecting apples while avoiding obstacles and collisions.

This project was created as part of an Android development project and demonstrates core Android game mechanics including custom drawing, touch input, animation loops, and score tracking.

Features
Classic Snake gameplay
Smooth animated movement
Multiple maps with different obstacle layouts
Apples that spawn randomly on the map
Score tracking during gameplay
High score tracking per map
Simple touch controls
Custom-drawn game objects

Gameplay
The objective of the game is to collect as many apples as possible without colliding with obstacles or the snake's own body.

Game mechanics include:
The snake grows longer each time it eats an apple
The player must avoid hitting blocks placed on the map
The game ends if the snake collides with a wall, obstacle, or itself
Each map contains a different obstacle configuration

Controls
The game uses touch input.
Swipe in a direction to move the snake
The snake continues moving in the last chosen direction
The player must react quickly to avoid collisions

Project Structure
Main components of the project include:

MainActivity
Handles the main Android activity and UI interaction.

GameView
Custom Android View responsible for:

Game loop
Rendering graphics to the canvas
Handling movement and collisions
Drawing snake, apples, and obstacles

Listener Interface
Used for sending score updates and game over events back to the activity.

Technologies Used
Kotlin
Android SDK
Android Canvas API
Android View system
Handler / game loop timing

Download the app from google play store.

Author
Michael Iveson
