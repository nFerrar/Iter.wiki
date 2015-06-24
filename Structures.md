Description:
===

Structures are a unique type of thing in Iter. They are a structure present within a room that cannot be moved but can be interacted with and examined. Some examples would be a lever, a mysterious wall or suspicious bookcase.

While their functionality could also be achieved with an item, structures have a much simpler construction, and as such can be both quicker to use and advantageous to be distinct from items.

With that said, lets have a look at their construction:

    def __init__(self, name, description, bUseable, bUseAlone, otherItem, useEvent, bExamineEvent, examineEvent):

And for reference, here is a fully defined structure:

    wall = Structure("a suspicious wall", "a wall that seems a little off. With a closer inspection, it almost sounds hollow.", False, False, "none", "none", True, hiddenDoorEvent)

As you can see it is decidedly simpler than an item. Lets look at each variable individually.

Variables:
===

Name
---

String: The name of the structure, as it will appear when the room is searched. Should be short.

Description
---

String: A descriptive sentence, should start in lowercase as it will be proceeded in the manner of "You see ".

bUsable
---

Bool: Set to true if this Structure can be used.

bUseAlone
---

Bool: Set to true if this structure can be used on it's own. Set to false if it must be used with another object.

otherItem
---

String: the name of the other Item this Structure needs to be used with (if both previous Bools are true).

useEvent
---

EventObject: the event object which should be triggered upon successful use of this structure

bExamineEvent
---

Bool: Set this to true if you would like this structure to trigger an event when it is examined. This can be in conjunction with the Use event.

examineEvent
---

EventObject: the event that will be triggered if the structure is examined.

Additional:
===

Like items, the Iter engine requires a list of all structures to be present for searching/referencing. Ensure it is called structureList and has its entries in string, as follows:

    structureList = ["wall", "switch", "door",]

Summary:
===

Structures, while not entirely necessary, do allow a small amount of extra flexibility to them, and also free up some room when you may have hundreds of items declared.
Their flexibility comes from being able to trigger two different events when either examined or used, and their comparitive simplicity to Items makes for more expedited game creation.