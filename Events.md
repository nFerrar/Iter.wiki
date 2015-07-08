Description:
===

Events are the life blood of the Iter engine. Although their capabilities are simplistic on their own, the fact that they can be triggered by any player interaction means that they can take the place of very advanced game mechanics, so long as they are suitably built.

Variables:
===

Event's have deceptively few variables, as their power comes from built-in functions. Nevertheless, let's look at what they need to be defined.

    def __init__(self, Location, Character, EventActions, EventOrder, Repeat, bToConversation, NPC):

Compared to any other Class in Iter, this is a mall list. Let's look at one being made:

    testEventActions = {
	"PRINT" : "It seems you won't be able to go any further for now, have some clothes and a wallet.",
	"ADDTOINVENTORY" : "clothing",
	"ADDITEM" : "wallet",
	}
    testEventOrder = ["PRINT", "ADDTOINVENTORY", "ADDITEM"]
    testEvent = Event("none", "none", testEventActions, testEventOrder, -1, False, "none")

Clearly, something sneaky is being done, with three out of seven variables being "none". Let us look at them individually.

Location
---

Null: This variable should be a string of "none" at all times. It is handed the current Zone when it is Triggered.

Character
---

Null: as above, this should be a string "none", as it is handed the current player status at trigger time.

EventActions
---

Dictionary of stuff: These are complicated and are fully explained below. The Key is the type of action, and the value is the content of that action.

EventOrder
---

List of EventAction(String): Since dictionaries are not ordered in Python, the Event will use this List(which is ordered) to perform the actions in the correct sequence, which can be very important for certain Events (moving rooms and altering their contents, for example.). Due to this, the Iter engine currently only can run events that use any action no more than once, but they can trigger other events, so a chain of events could perform the same action any number of times.

Repeat
---

Integer: This is how many times the event should run before closing down. So if this is set to 1 it will run once. If it is set to 5 it will run five times. If you want the event to run indefinitely, set this to -1.

bToConversation
---

Bool: Set this to true if this event should end by putting the Player into a conversation with an NPC. If false it will simply end the event as normal. This is good for events that are triggered from within a conversation that needs to continue post-event.

NPC
---

String: The name of the NPCObject that this event should make the player talk to, if bToConversation above is set to True. If it is False then leave this as a string of "none"

Additional:
===

So with all that sorted, what the hell are Events? Clearly their variable names alone do not glean much knowledge upon their usage. Let's look at what actions they can perform.

Event Actions:
---

Event actions are the actions that Events can perform in running. Each can only be done once per-event, but as you will see below, Events can trigger other events, and as such can overcome this short coming while I work on a fix.
Lets look at the Actions:

-**PRINT** (Print)

Takes a string {"PRINT" : "Print this."} to be displayed to the screen.

-**ADDTOINVENTORY** (Add To Inventory)

Takes a list {"ADDTOINVENTORY" : ["cloth", 1]} and adds the first value (The item) to the player inventory, setting the quantity to the second value.

-**REMOVEFROMINVENTORY** (Remove From Inventory)

Takes a list {"REMOVEFROMINVENTORY" : ["cloth", 1]} and removes the first value (the item) from the player inventory, taking as many as listed in the second value.

-**ADDITEM** (Add Item)

Takes a list {"ADDITEM" : ["cloth", 1]} and adds the first value (the item) to the current Zone, using the second value as quantity.

-**REMOVEITEM** (Remove Item)

Takes a list {"REMOVEFROMINVENTORY" : ["cloth", 1]} and removes the first value (the item) from the current Zone, taking as many as listed in the second value.

-**TELEPORT** (Teleport)

Takes a string of the name of a Zone, and teleports the player to that zone without informing them {"TELEPORT" : "testZone"}. Good for making a Zone 'change' some way, like suddenly going dark, suddenly aging, or literally Teleporting the player elsewhere.

-**ADDEXIT** (Add Exit)

Takes a list {"ADDEXIT" : ["north", "testZone"]} and adds the second value as a roomObject in the direction of the first value.

-**REMOVEEXIT** (Remove Exit)

Takes a list {"ADDEXIT" : ["north", "testZone"]} and removes the second value as a roomObject from the direction of the first value.

-**WAIT** (Wait)

Takes a string {"WAIT" : "This is the text."} and will display that text (optional) and then wait for the player to press Enter. Good for pages in a book.

-**ADDSTRUCTURE** (Add Structure)

Are you seeing a pattern yet? This takes a string, the name of a structureObject, and adds it to the current Zone. {"ADDSTRUCTURE" : "pillar"}.

-**REMOVESTRUCTURE** (Remove Structure)

This should be simple. This takes a string, the name of a structureObject, and removes it from the current Zone. {"ADDSTRUCTURE" : "pillar"}.

-**ADDNPC** (Add NPC)

Takes a string {"ADDNPC" : "bob" } and adds the correlating NPC to the current zone.

-**REMOVENPC** (Remove NPC)

Takes a string {"ADDNPC" : "bob" } and removes the correlating NPC to the current zone.

-**ADDTONPCINVENTORY** (Add To NPC Inventory)

Takes a list, where the first value is the NPC, the second is the Item, and the third is the quantity {"ADDTONPCINVENTORY" : ["bob", "cloth", 1]} and adds the item to the NPC in the indicated amount.

-**REMOVEFROMNPCINVENTORY** (Remove From NPC Inventory)

Takes a list, where the first value is the NPC, the second is the Item, and the third is the quantity {"ADDTONPCINVENTORY" : ["bob", "cloth", 1]} and removes the item from the NPC in the indicated amount.

-**RANDOMEVENT** (Random Event)

Takes a list of event names in string form {"RANDOMEVENT" : ["event1", "event2", "event3"]} and rolls and random number generator to select an event at random, and then triggers it. Weight can be achieved by having a random event roll another random event (kind of like confirming a crit, if your into that.).

*This must be the last eventAction for the event it is in.*

-**EVENT** (Event)

Takes an event name in String form {"EVENT" : "event1"} and triggers that event, ending the current one.

*This must be the last eventActon in the event it is in.*

-**MODIFYPCHP** (Modify PC HP)

Takes an integer (positive or negative) and adds it to the Player current HP. {"MODIFYPCHP" : -10 }

-**MODIFYPCSP** (Modify PC SP)

Takes an integer (positive or negative) and adds it to the Player current SP. {"MODIFYPCSP" : -10 }

-**MODIFYPCMP** (Modify PC MP)

Takes an integer (positive or negative) and adds it to the Player current MP. {"MODIFYPCMP" : -10 }

-**MODIFYPCMIND** (Modify PC Mind)

Takes an integer (positive or negative) and adds it to the Player current Mind stat. {"MODIFYPCMIND" : -10 }

-**MODIFYPCBODY** (Modify PC Body)

Takes an integer (positive or negative) and adds it to the Player current Body stat. {"MODIFYPCBODY" : -10 }

-**MODIFYPCSPIRIT** (Modify PC Spirit)

Takes an integer (positive or negative) and adds it to the Player current Spirit stat. {"MODIFYPCSPIRIT" : -10 }

-**SETPCHP** (Set PC HP)

Takes an integer (positive only) and sets the player HP to that amount. {"SETPCHP" : 50}

-**SETPCSP** (Set PC SP)

Takes an integer (positive only) and sets the player SP to that amount. {"SETPCSP" : 50}

-**SETPCMP** (Set PC MP)

Takes an integer (positive only) and sets the player MP to that amount. {"SETPCMP" : 50}

-**SETPCMIND** (Set PC Mind)

Takes an integer (positive only) and sets the player Mind to that amount. {"SETPCMIND" : 50}

-**SETPCBODY** (Set PC Body)

Takes an integer (positive only) and sets the player Body to that amount. {"SETPCBODY" : 50}

-**SETPCSPIRIT** (Set PC Spirit)

Takes an integer (positive only) and sets the player Spirit to that amount. {"SETPCSPIRIT" : 50}

Trigger Conditions:
---

Within Iter events are triggered by a variety of actions, either performed by the player, other events, or the engine itself. If an item, container, structure or NPC has an event attached, it will also need a trigger condition defined.

The following list contain the various trigger conditions available in Iter 1.0 (case sensitive0:

**"searchZone"**

For events attached to Zones, this will trigger when the player searches the Zone for items/contents.

**"examineItem"**

For events attached to items, containers, NPCs, Zones and structures. Will trigger when they are examine by the player.

**"openContainer"**

For containers, trigger when the player opens said container.

**"closeContainer"**

For containers, triggers when the container is closed.

**"pickupItem"**

For items, triggers when the item is picked up by the player.

**"dropItem"**

For items, triggers when the player drops the item.

**"useItem"**

For Items and structures, triggers when the player uses said item/structure.

**"enterZone"**

For Zones, triggers when the player enters the zone. (Good for random battles!)

**Conversations:**

Conversations with NPCs can also trigger events, however, rather than using any predefined trigger condition, they simple are triggered by the same keyword the NPC conversation tree uses to find it's responses. See NPCs for more info.

Summary:
===

Events are where the entirety of Iter's power comes from.

You could attach an events to an item and make it a health potion.

You could attach a random event to a zone and make it roll for enemies or items.

You can attach an event to a container, telling the player that they have been sprayed with a gas, and teleport them to a new room where they wake up.

Needless to say, as Iter grows, the potential uses of this system will expand. Stay tuned.