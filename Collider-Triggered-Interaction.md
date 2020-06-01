You can also set up objects to interact without needing an **Interactable** component - you can trigger interactions simply by colliding with objects. Instead of an Interactable component, you simply add an **ObjectCollider3D** component. It works similarly to adding items to the OnInteract list, but instead the triggers are when collistions start (enter), continue (stay) and finish (exit).

Create a cube, and drag onto it the ObjectCollider3D script from GAD375.Prototyper/Scripts/Actions

![ObjectCollider3D](https://user-images.githubusercontent.com/2684008/83449901-f454ea00-a486-11ea-8736-4cf58025d203.JPG)



