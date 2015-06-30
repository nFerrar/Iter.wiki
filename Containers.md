Description:
===

A Container is a type of object in Iter which can be opened and closed. It also has an internal inventory of items, and when it is opened, these items are added to the zone. When it is closed, it looks for the items that 'were' in it and removes them again. If it can't find them it removes them from it's own inventory instead, meaning they aren't an infinite supply of items.

Due to the nature of text games, it doesn't have to be a box. It can be a hollow of a tree, the contents of a pocket dimension, or anything you can imagine.

Variables:
===

There are many variables in the Container Object, very many. More than any other class in Iter, suprisingly. Her they are laid out in the object:

    def __init__(self, name, description, bPickUp, openDescription, contents, openText, closeText, bOpen, bUseable, bUseAlone, useWith, useText, bEvent, Trigger, Event, bLocked, keyItem, lockedText, unlockText, lockedDesc, bDestroyKey, keyDestroyText):

Obviously this is not completely descriptive. Here is a container being created:

    boxContents = {
	"key" : 1,
	"cloth" : 5,
	}
    box = Container("a box", "a wooden crate, covered in dust. It looks old, and has hinges on the back edge.", False, "an open wooden box, emanating a musty small from it's dark interior.", boxContents, "As you slowly open the box it's hinges give a protesting groan and despite your gentle motions you are surrounded by a plume of dust which slowly settles to the floor.", "You close the box with a creak.", False, False, False, "None, error", "none, error", True, "closeContainer", boxEvent, False, "none", "none", "none", "none", False, "none")

A large amount of information to be sure. Lets break those Variables down individually:

name
---

String: The name of the container, as it will appear in searches. Make this short.

description
---

String: The description of the Container when it is closed. Can be long, and should be begun in lowercase, usually proceeded by "You see ".

bPickUp
---

Bool: This should be true if this container can be picked up by the player (I just realised I have not tested this AT ALL, what fuckery awaits I wonder?)

openDescription
---

String: The long description of the container when it is opened. This way when the Container is examined, it will display a description that informs the player if it is open or not.

contents
---

Dictionary: This is where you declare the container's contents. An example:

    boxContents = {
	"key" : 1,
	"cloth" : 5,
	}

The keys should be the name of the Item Object as a String and the value should be the quantity.

openText
---

String: This is the text that will displayed when the container is opened. Use to describe what happens when it is opened. Standalone. Should begin capitalised.

closeText
---

String: Text displayed when closing the Container. Standalone, begins capitalised.

bOpen
---

Bool: True if you want to have the container open initially. Note the effects of this on a Zones contents if the box is closed. Being open initially means it's contents wont be added to the room until it is closed and reopened.

bUseable
---

Bool: Is the container Useable, as distinct from opening and closing. If so, set to True.

bUseAlone
---

Bool: Can the container be used on its own? If yes, set to True.

useWith
---

String: If the container needs another item/container to be used with, this is its Name in string form.

useText
---

String: What text to display when the container is successfully used. Standalone, and should start with a capital.

bEvent
---

Bool: True if this container has an event attached to it.

Trigger
---

String: the trigger circumstance for the event attached to this container. See Events for details on triggering circumstances.

Event
---

EventObject: The event to be triggered by this container when the Trigger condition is met.

bLocked
---

Bool: True if the container should be locked. The container should also be closed (bOpen = False)

keyItem
---

String: Name of Item Object needed to unlock this Container (must be in the player inventory).

lockedText
---

String: Standalone (capitalised) text to display if the player tried to open a locked container without the keyItem.

unlockText
---

String: Standalone text to display when the player successfully unlocks the container (proceeds the opening text).

lockedDesc
---

String: Standalone text to display when the player examines this container while it is still locked.

bDestroyKey:
---

Bool: True if the keyItem should be destroyed(removed from the player inventory) when they unlock this container.

keyDestroyText:
---

String: Standalone text to be displayed when/if the keyItem is destroyed, to explain why the player no longer has that item. Optional, but recommended.

Additional:
===

As with Items, all containers need to be registered in the itemList variable in the engine.

Summary:
===

Containers add that extra level of exploration and investigation to the world of your game.