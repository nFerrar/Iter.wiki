Description:
===

A Zone is a location in which the player can be. A small room, an open field, a dreamscape. The uses are limited only by imagination, or rationalisation.

Variables:
===

A fully defined Zone object would look like this:

    TestRoomReferences = ["room", "area", "surroundings", "zone",]
    TestRoomDescription = "a small and uninteresting room. You don't remember how you got here, or even what this place is but you know it's the beginning of something much larger than you."
    TestRoomContents = {
    	"light" : 1,
    	"box" : 1,
    	"cloth" : 3,
    	}
    TestRoomExits = {
    	"south" : "TestHall",
    	}
    TestRoomStructures = []
    TestRoomNPCs = ["bob"]
    TestRoom = Zone("Test Room", TestRoomReferences, TestRoomDescription, TestRoomContents, TestRoomExits, False, "none", "Not Locked, this is an error.", "Wasn't locked, this is an error.", False, "No key item, this is an error.", False, "none, error", "none", TestRoomStructures, TestRoomNPCs)

As you can see there are a lot of variable present. Lets look at the actual Object class of Zone:

    class Zone(object):

	def __init__(self, name, references, description, contents, exits, bLocked, keyItem, blockedText, unlockText, bDestroyKey, keyDestroyText, bEvent, Trigger, Event, structures, npcs):

That's better.

These 16 variables are all there is to now about any Zone the player may be in.

Name:
---

String: This is the name of the Zone. It must be unique to this Zone as it is used to identify it and use it.

References:
---

List of Strings: This is a series of words that you think the player would be likely to refer to the Zone by. Eg: room, area, location, field, closet etc. Any amount of appropriate words to describe this Zone.

Description:
---

String: The long description of the Zone. Write this assuming that it will always be proceeded with "You're in ". So begin with lowercase, usually "a" or "an".

Contents:
---

Dictionary: The contents of the Zone. This dictionary should be structured as follows:

    ZoneContents = {
    "itemA" : 1,
    "itemB" : 3,
    }

The key ("itemA" and "itemB") is the name of the Item Object you wish to have in the room. (This object must also be defined, see Items).
The value (1 and 3) is the quantity of this Item. So in the above example there is 1 itemA and 3 itemB's in the Zone.

Exits:
---

Dictionary: This contains all the adjacent Zones which the player can travel to from this Zone. It should be defined thus:

    ZoneExits = {
    "north" : "ZoneB",
    "down" : "ZoneC",
    "turnwise" : "TwilightZone",
    }

The key ("north", "down" and "turnwise") are the "direction" in which the player will say they want to move. This can be any string.
The value is the name of the Zone object that "direction" will take the player. It is case sensitive and you must also define that Zone.

bLocked:
---

Bool: Indicates where this Zone is locked or not. If TRUE, a player trying to travel to it will be told they cannot enter it, and will remain in the previous Zone.

keyItem:
---

String: the (case sensitive) name of the Item the player needs to unlock this Zone.

BlockedText:
---

String: The text that will be displayed to the player if they try to travel to this Zone while it is still bLocked. Describe what is blocking them, or why they cannot progress. Is a standalone sentence (start with capital letter).

UnlockText:
---

String: the text to display when the player travels to this Zone with the correct KeyItem. Describe them unlocking a door, blowing up a boulder, or becoming fluid and passing through a prison gate.

bDestroyKey:
---

Bool: Should the key item be destroyed when the player unlocks this Zone? If False the player will keep the Key Item.

KeyDestroyText:
---

String: Text that will display if bDestroyKey is True. Can be blank, but use it to describe a key snapping, dynamite exploding or dignity evaporating.

bEvent:
---

Bool: Does this Zone have an event attached to it? If yes, then True. If not then False.

Trigger:
---

String: This is the trigger condition for the attached Event. See the Events page for a full list of Event Triggers.

Event:
---

String: The name of the Event object attached to this location. Case Sensitive.

Structures:
---

List: The (case sensitive) names of any Structure Objects in the Zone.

NPCS:
---

List: The (you guessed it case sensitive) names of any NPC Objects in the Zone.



Summary:
===

As you can see, Zone's are versatile and complex. But this complexity lends them to almost unlimited applications.
Also, it's still easier than building a full 3D world in UE or Unity.