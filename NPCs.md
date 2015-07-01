Description:
===

NPCs are anything or anyone that could be considered a semi-sentient being. Specifically, they have stats, an inventory and the option to be talked to. They can also be fought, either attacking the player of being attacked by the player. They have a long list of variables and can be quite in-depth. Let's have a look:

Variables:
===

Here is the object definition:

    class NPC(Person):##NPCs. Anything other than the player.
	def __init__(self, name, pronouns, inventory, Mind, Body, Spirit, HP, SP, MP, description, bEvent, Trigger, Event, Convo, bAggressive, Attacks):

As you can see, there is a decent collection of variables. Let's look at one being built:

    bobInv = {
	"clothing" : 1,
	"wallet" : 1,
	"shin" : 50,
	}
    bobPronouns = {
	"he" : "He",
	"his" : "His",
	"him" : "Him",
	}
    bobConvo = {
	"intro" : {
		"introtext" : "'What can I help you with?'",
		"none" : "'I'm sorry. My responses are limited, you must ask the right questions.'",
		"who" : {
			"introtext" : "Who do you want to know about?",
			"me" : "'You? I don't know. If you can't remember then that's something you may want to look into.'",
			"i" : "'You? I don't know. If you can't remember then that's something you may want to look into.'",
			"you" : {
				"introtext" : "What do you want to know about me?",
				"who" : "'I'm Bob, the two dimensional test character who has even less programming behind him than a box. Give me time and I may become a bit more complicated. Until then fuck you and your organic privilege.",
				"where" : "'I'm from nowhere in particular, which is a lovely place this time of year.'",
				"why" : "'I'm only here because Nic needed a way to test NPCs quickly.'",
				"how" : "'I got here through the magic of code. I'm also in the wall.'"
				},
			},
		"here" : "'This is only a small test area. There are three different locations you can visit...well four technically, but as far as your concerned there are only three. Don't expect much from any of them though.'",
		"fuck" : "'Watch your profamity.'",
		"where" : "'This place is just a construct. A framework. Someday it may be a wondrous place of adventure, but right now it is the worldly equivalent of scaffolding held up by google and machete-like practises.'",
		"goodbye" : "'Get the fuck out.'",
		},
	}
bobEvent = {
	"fuck" : "bobFuckEvent",
	"me" : "bobMeEvent",
	"how" : "bobHowEvent",
	"playerHP_Victory" : "grueHPvictory",
	"playerHP_Lose" : "grueHPloss",
	"playerSP_Victory" : "grueSPvictory",
	"playerSP_Lose" : "grueSPloss",
	"playerMP_Victory" : "grueMPvictory",
	"playerMP_Lose" : "grueMPloss",
	}
    bob = NPC("Bob", bobPronouns, bobInv, 10, 10, 10, 100, 100, 100, "a short, uninteresting fellow with strange, oddly arranged facial features that you'd think make him easy to remember, but somehow have the opposite effect.", True, "none", bobEvent, bobConvo, False, playerAttacks)

Quite large and complex, our Bob is, isn't he?

As you can see, there is a large amount of nested data. This will all be covered below. For now, let's break Bob down into his component parts.

Additional:
===

here

Summary:
===

here