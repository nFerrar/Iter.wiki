Structures are a unique type of thing in Iter. They are a structure present within a room that cannot be moved but can be interacted with and examined. Some examples would be a lever, a mysterious wall or suspicious bookcase.

While their functionality could also be achieved with an item, structures have a much simpler construction, and as such can be both quicker to use and advantageous to be distinct from items.

With that said, lets have a look at their construction:

    def __init__(self, name, description, bUseable, bUseAlone, otherItem, useEvent, bExamineEvent, examineEvent):

And for reference, here is a fully defined structure:

    wall = Structure("a suspicious wall", "a wall that seems a little off. With a closer inspection, it almost sounds hollow.", False, False, "none", "none", True, hiddenDoorEvent)

As you can see it is decidedly simpler than a item. Lets look at each variable individually.

DO THE THING HERE>
