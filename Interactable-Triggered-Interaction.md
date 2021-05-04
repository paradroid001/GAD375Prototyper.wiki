Objects with the **Interactable** component can be interacted with by pressing the interaction key when in range. If multiple interactable components are present, the first one found will interact.

What happens when an interaction occurs depends on what is in the 'OnInteract(GameObject)' list of the **Interactable** component. You can add to the list by pressing the plus (+) button - the new entry will need a GameObject to work on, and a method to run from one of its components, which you select from a dropdown. The GameObject does not have to be the same object that has the **Interactable** component - you could trigger methods on other objects, but most of the time it is convenient for it to be the same object. 

With the Character, press plus on the OnInteract() component, and then drag the Dialogue component (by its title) into the GameObject slot (the first slot) of the newly created row. This just sets the current object as the GameObject, but you still need to select Dialogue->StartDialogue from the dropdown for it to trigger the dialogue.

![FirstInteraction](https://user-images.githubusercontent.com/2684008/83447813-94a90f80-a483-11ea-93af-9047d3afc5e7.JPG)

To create some simple dialogue, duplicate one of the dialogue files (with CTRL+D) from Example/Dialogue and rename it Floki.yarn, and then edit its contents to look like this:

```
title: Floki.Greeting
---
Floki: Hello, Ragnar!
===
```

Drag this yarn file into the Dialogue Script slot of the Dialogue component, and type Floki.Greeting as the StartNode.

![FirstDialogue](https://user-images.githubusercontent.com/2684008/83447961-ccb05280-a483-11ea-8ce6-5cba5512da1e.JPG)

You can now play the scene, walk to the character, and press the interaction key, and Floki will say hi.

[Next - Creating Dialogue](https://github.com/paradroid001/GAD375Prototyper/wiki/Creating-Dialogue)