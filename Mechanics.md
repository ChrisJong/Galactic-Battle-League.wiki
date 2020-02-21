### Movement/Hovering  
  
Players are able to move their [hovertank](./Hovertanks) in all directions. This is controlled with the left stick on the XBox controller. They are able to rotate with the right stick.  

Movement is contained within HoverCarControl.cs, and is controlled via the Update() function. Hovering is done via four gizmos, initialised/drawn in OnDrawGizmos(). Otherwise the hovering is controlled in the Update() function.

### Shooting  
  
Players deal damage to enemy hovertanks by firing their weapons at them. Players shoot by pressing the right bumper button.

Shooting is also contained within HoverCarControl.cs, and is controlled via the Update() function.

### Respawning 

Respawning is done in the Death() function. The hovertank has the hovering force lowered to 0 to indicate that it is damaged/destroyed. The force is then set back to x, and position and rotation is set back to initial values for the stage.
