# Spec

## Purpose
To create an AI to control a hovertank in our game, GBL. It needs to be able to move, aim and fire the tank. To start with it will move towards, aim at, and fire at the nearest available enemy. To work with our game it will need to be written in either C# or javascript, and work in the Unity engine. It will need to be compatible with our already existing code, and change the existing code as little as possible to function. If we have the time, we will extend our AI to act more tactically (tactical analysis, steering) and/or have multiple possible difficulty levels.

## Scope
### In Scope
* Movement
* Aiming
* Firing
* Wall/obstacle avoidance

### Extension
* Navigation
* Tactical analysis
* Any particular skill/difficulty

### Out of scope
* Vehicle choice

## Requirements
### Functional requirements
* Predictive Aiming
* AI doesn't try to shoot through walls
* AI Ignores dead players
* AI Aims and fires at nearby players
* AI seeks nearby enemies
* AI moves on its own
* AI avoids walls
* AI seeks open spaces when not seeking enemy

### Technical requirements
* Existing code is changed as little as possible
* Written in C#

### Interaction requirements
* Other developers have easy access to disable the AI


## Milestones
* Spec by 11/06/2015
* Architecture by 11/06/2015
* Code+Validation Movement 13/06/2015
* Code+Validation Aim/fire 13/06/2015
* Code+Validation Combined 14/06/2015
* Post Mortem 15/06/2015
* Submit(able) by 15/06/2015


## Performance metrics
* Functionality
	* Code meets functional requirements
	 	* Must meet all functional requirements
* Reliability
	* Must not cause the game to cease working
		* Must cause no crashes during testing
	* Must work consistently
		* Functionality is always present
* Efficiency
	* Must maintain stable framerate on low-end hardware (laptops)
		* All group members must feel comfortable with framerate on laptops
* Maintainability
	* All non-trivial methods must have a comment describing their function
	* All variables must have appropriate names
		* All group members must feel that the names for each variable are appropriate
	* All classes must have a comment describing their purpose
* Portability
	* Existing game functionality is not removed.
		* The user should have the ability to access all of the original functionality if needed.