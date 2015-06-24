Description:
===

An item is any object that the player can pick up, look at, use, or otherwise interact with.


Variables:
===

Let's have a look at a fully defined Item:

    key = Item("a small key", "a small tarnished key of silver. it looks as though it hasn't been touched in  very long time.", True, False, False, "none error", "none error", True, "pickupItem", pickupKeyEvent)

A lot of text. Let's look at the Object definition for comparison:

    class Item(object):
	
	def __init__(self, name, description, bPickUp, bUseable, bUseAlone, useWith, useText, bEvent, Trigger, Event):

A bit clearer, no? No, didn't think so. Here is a more comprehensive breakdown of the definitions:

Name:
---

String: a short, name like description of the Item. Eg: "a small key", "a tarnished lightbulb". It is reccommended that the Object name also be an accurate name, as it is that word that the player must input.

Description:
---

String: A long description of the item. Write as though it will be proceeded by "You see ", so begin descriptions with "a" or "an" or something equally adequate.

bPickUp:
---

Bool: True if the player can pick up this item and add it to their inventory. False if it cannot be moved in this manner.

bUsable:
---

Bool: True if the item can be used.

bUseAlone:
---

Bool: True if you only need to use this item on its own. Eg a switch, button or computer. False if this Item needs to be used with another Item.

UseWith:
---

String: The name of the other item this one must be used with. This does not have to go both ways, so itemA might have to be used with itemB, but itemB can also be used on its own.

UseText:
---

String: The text to display upon successful use of this item, along or otherwise. this text is standalone and should start capitalised.

bEvent:
---

Bool: Does this item have an event attached to it? If yes, True.

Trigger:
---

String: The triggering circumstance which will activate the attached Event. See Events for a full list of trigger circumstances.

Event:
---

EventObject: The Event attached to this item.

Additional:
===

There also needs to be a variable in the engine called itemList, containing a list of all items in the game.

An example of it would be:

    itemList = ["light", "box", "key",]

Note that these strings are the name of the ItemObject itself, not the name variable stored in the Item.

Summary:
===

As with most components of the Iter engine, Items can be used on their own or with an event. Events are where the majority of Iter's power comes from, but flavour text can also be made without having to define a whole Event.