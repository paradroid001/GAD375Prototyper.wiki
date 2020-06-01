# Interaction from a Blank Scene

To begin creating objects for interaction once you have created a new scene:
Create a plane.
From the Example/Prefabs directory, drag the Player into the scene. This allows movement and camera control via the **Simple Character Controller** component, and will allow interaction via the **Interaction** component.


![CharControllerandInteraction](https://user-images.githubusercontent.com/2684008/83441676-7f2ee800-a479-11ea-8efc-5d790f27431f.JPG)


* You can change the character move speed in the **SimpleCharacterController** component.
* You can change the interaction key in the **Interaction Component**


Delete or disable the Main Camera now, because the character already has its own camera.


Now drag in the Character prefab, and by setting a value in the Character Name field of the Character component, this name will be displayed above the character's head when you press Play. There is no link between this name and any dialogue, it's purely a literal name to display.

To be able to see dialogue and keep track of which dialogue nodes have been visited, we lastly need the Game Manager prefab, which has been preconfigured with everything needed. Drag it into the hierarchy from Example/Prefabs.

Your scene is now ready for your first interaction, and dialogue. 