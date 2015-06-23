Structures are a unique type of thing in Iter. They are a structure present within a room that cannot be moved but can be interacted with and examined. Some examples would be a lever, a mysterious wall or suspicious bookcase.

While their functionality could also be achieved with an item, structures have a much simpler construction, and as such can be both quicker and advantageous to be distinct from items.

With that said, lets have a look at their construction:

    def __init__(self, name, description, bUseable, bUseAlone, otherItem, useEvent, bExamineEvent, examineEvent):
     		self.name = name
    		self.description = description
    		self.bUseable = bUseable
    		self.bUseAlone = bUseAlone
    		self.otherItem = otherItem
     		self.useEvent = useEvent
	 	self.bExamineEvent = bExamineEvent
     		self.examineEvent = examineEvent