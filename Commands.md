* visited("nodename") returns true or false if this node has already been run.
* call message("your message") prints a message to the 'Status Messages' area of the screen.
* The rest of the commands allow object manipulation.

The format of the commands is <<COMMAND OBJECTNAME VALUE>>
* The COMMAND is one of the below commands
* The OBJECTNAME is the name of the gameobject (which will 'receive' the command) to try to affect, in the scene heirarchy. It's case sensitive, and if there's duplicates with the same name, it is undefined which one it will try to run the command on. Probably the first one.
* The VALUE (sometimes not needed) is passed to the receiving object, and is used by that script - it could be the name of something, or a number - how it is used and what the value should be is defined per command, below.

## Moving Objects ##
### move
**Syntax:** ```<<move receivername destinationame>>```

Move requires the name of a receiving object, and the "name" of a destination position.

**Example:** ```<<move George spawnposition3>>```

The object (George in the example above) will need to have an Object Mover component, which defines:
* the movement speed (a positive number, negative numbers would have undefined behaviour)
* the distance threshold - how close the object needs to be to the destination to be considered AT the destination
* a list of known destinations - each has a name, and a transform. The position name received in the command is the position this object will try to move to, at the speed setting.
* it will move in a straight line, and move through objects.
* if there are solid objects in the way, it should move through them, but it may get stuck - this would be a bug.
### teleport
**Syntax:** ```<<teleport receivername destinationmae>>```

Similar to Move, Teleport requires an receiver object name and a destination position name.

**Example:** ```<<teleport Ringo spawnposition3>>```

The object (Ringo in the example above) will need to have an Object Mover component, which defines:
* a list of known destinations - each has a name, and a transform. The position name received in the command is the position this object will try to teleport to.
The speed and distance threshold variables are unused for teleport, it just happens instantly, to the exact position of the destination transform.

## Turning Objects On or Off ##
### show
**Syntax:** ```<<show recievername objectname>>```

Show will make sure an object is showing in the scene. This is simply done by making sure the object is 'turned on' (active) in the scene.

**Example:** ```<<show BarrierObject self>>```

The receiving object will need an Object Enabler component on it, and in the list of known objects, some object will need to be associated with whatever 'objectname' is passed through. Often, the receiving object itself is the one that needs to be shown, so it's easy enough to make an entry called 'self' and drag the object in. But theoretically it could be any object.

### hide
**Syntax:** ```<<hide recievername objectname>>```

Hide will make sure an object is hidden in the scene. This is simply done by making sure the object is 'turned off' (inactive) in the scene.

**Example:** ```<<hide BarrierObject self>>```

The receiving object will need an Object Enabler component on it, and in the list of known objects, some object will need to be associated with whatever 'objectname' is passed through. Often, the receiving object itself is the one that needs to be hidden, so it's easy enough to make an entry called 'self' and drag the object in. But theoretically it could be any object.

### enable
**Syntax:** ```<<enable recievername behaviourname>>```

Enable will make sure a specific behaviour (script) is running on a target object. If it's already running it will have no effect.

##Example:** ```<<enable FloatingOrb GravityScript>>```

The receiving object will need an Behaviour Enabler component on it - in this case the object FloatingOrb would have a Behaviour Enabler, and in the list of behaviours, some monobehaviour component has been dragged in to be associated with the name GravityScript. When this command is recieved, the behaviour associated with GravityScript is enabled.

### disable
**Syntax:** ```<<disable recievername behaviourname>>```

Disable will make sure a specific behaviour (script) is not running (disabled) on a target object. If it's not running it will have no effect.

##Example:** ```<<disable FloatingOrb GravityScript>>```

The receiving object will need an Behaviour Enabler component on it - in this case the object FloatingOrb would have a Behaviour Enabler, and in the list of behaviours, some monobehaviour component has been dragged in to be associated with the name GravityScript. When this command is recieved, the behaviour associated with GravityScript is disabled.

## Changing the Appearance of Objects ##
### animate
**Syntax:** ```<<animate recievername animationname>>```

Description of command

**Example:** some example

The receiving object will need an Object Animator component on it

### material
**Syntax:** ```<<enable material materialname>>```

Description of command

**Example:** some example

The receiving object will need a Material Swapper component on it

### Sound
**Syntax:** ```<<sound recievername soundname>>```

Description of command

**Example:** some example

The receiving object will need an Object Sound component on it, and an Audio Source component (this gets auto added if you add an Object Sound component)

## Time ##
### delay
**Syntax:** ```<<delay recievername actionname,delaytime>>```

Description of command

**Example:** some example

The receiving object will need an Delay component on it.