# AI Design Architecture

## UML Diagram
![UML Diagram](https://slack-files.com/files-pub/T03S6ETTG-F068QRQUV-a38902dea9/gbl_ai__3_.png)

## AI Diagram
![AI Diagram](https://slack-files.com/files-pub/T03S6ETTG-F068QJ5CZ-afcd3d6fc6/ai_diagram.jpg)

## Notes
### HoverCarControl
* isAI
	* Determines whether the tank will be controlled by the AI controller
* aiController
	* A reference to the AI controller
* Update()
	* Update() needs to be modified to take AI control if isAI is true
	* It will need to call AIUpdate(playerNum)
	* It will then use the AI's moveX, moveY, and turn axes to determine movement, and the fire value to determine if it should fire.
	* It will then call AIReset()

### AIController
* player1Heavy: GameObject
	* Reference to the player one heavy hovertank
* player1Light: GameObject
	* Reference to the player one light hovertank
* player2Heavy: GameObject
	* Reference to the player two heavy hovertank
* player2Light: GameObject
	* Reference to the player two light hovertank
* player3Heavy: GameObject
	* Reference to the player three heavy hovertank
* player3Light: GameObject
	* Reference to the player three light hovertank
* player4Heavy: GameObject
	* Reference to the player four heavy hovertank
* player4Light: GameObject
	* Reference to the player four light hovertank
* moveX: float
	* A value between -1 and 1, determining how much of its force the tank uses to move left/right
* moveY: float
	* A value between -1 and 1, determining how much of its force the tank uses to move forwards/backwards
* turn: float
	* A value between -1 and 1, determining how much of its turn force the tank uses to turn left or right.
* fire: bool
	* A boolean value determining whether the hovertank is firing or not
* AIUpdate(int: playerNumber): void
	* Updates the variables moveX, moveY, turn, and fire
* AIReset(): void
	* Resets the variables moveX, moveY, and turn to 0, resets the variable fire to false