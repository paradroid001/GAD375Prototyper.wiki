You can also set up objects to interact without needing an **Interactable** component - you can trigger interactions simply by colliding with objects. Instead of an Interactable component, you simply add an **ObjectCollider3D** component. It works similarly to adding items to the OnInteract list, but instead the triggers are when collistions start (enter), continue (stay) and finish (exit).

Create a cube, and drag onto it the ObjectCollider3D script from GAD375.Prototyper/Scripts/Actions

![ObjectCollider3D](https://user-images.githubusercontent.com/2684008/83449901-f454ea00-a486-11ea-8736-4cf58025d203.JPG)

The **Collision Tag** dropdown specifies which tag should be 'looked for' when collisions happen with this object. Most of the time you are going to want the object to be looking for the player, which is tagged Player by default.

The **Col Type** specifies if the collider on this object has been set to trigger (non solid) or not (solid collisions), so check if the collider's isTrigger is ticked or not, and set this dropdown to match.

If you also want to match collisions on the name of an object (as well as the tag) you can tick the Also Check Name box and type the name you are matching. Mostly you won't need to do this, the tag should be enough.

Now you can add commands when the collider touches an item with the specified tag in the same way you do with the **Interactable** component - clicking plus (+) on the OnEnter event. We could then have a dialogue component on this object and make the object speak when we collide with it, but let's try something different.

From GAD375.Prototyper/Scripts/Actions drag an **ObjectEnabler** script onto your cube. Then we will set it up to reference itself. In the ObjectEnabler's Objects property, change the size to 1, and you will see a new entry appear. In the 'name' field, type **self**, and for the data field, drag the cube object itself from the heirarchy into the slot. The **ObjectEnabler** now knows about one object - itself, and it's nickname is 'self'. You of course could add other objects but they must all have unique nicknames. For now, we only need this one.

![ObjectEnabler](https://user-images.githubusercontent.com/2684008/83483042-55ef7580-a4d4-11ea-894a-dc67c8de7ac1.JPG)

In the **ObjectCollider3D**, create a new OnEnter event and drag in the ObjectEnabler component (you can drag by the title) that is already on the cube. From the dropdown we select **ObjectEnabler->DisableObject(string)** and in the string field we type **self** - it must match the nickname we gave the object in the ObjectEnabler component.

![ColliderDisable](https://user-images.githubusercontent.com/2684008/83483417-34db5480-a4d5-11ea-966f-4ea65c78c984.JPG)

If we play the game now, when we come into contact with the cube, it should disappear. This general idea applies to all interactions and action / command components - you can set up interactions this way.



