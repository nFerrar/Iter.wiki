Description:
===

NPCs (Non-Player Characters) are anything or anyone that could be considered a semi-sentient being. Specifically, they have stats, an inventory and the option to be talked to. They can also be fought, either attacking the player or being attacked by the player. They have a long list of variables and can be quite in-depth. Let's have a look:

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

name
---

String: This is the characters name. Stands on its own.

pronouns
---

Dictionary of Strings: This is the pronouns by which this character should be referred. The Dictionary should always have the same Keys, as follows for a male NPC:

    NPCPronouns = {
	"he" : "He",
	"his" : "His",
	"him" : "Him",
	}

A female NPC would have the following:

    NPCPronouns = {
	"he" : "She",
	"his" : "Her",
	"him" : "Her",
	}

The key is used by the engine to determine which should be used in which instance. You should always capitalise these pronouns, so they can be used at the beginning of sentences.

inventory
---

Dictionary of Integers: This is the NPCs inventory, the key being the Item as defined, and the value being the quantity.

Mind
---

Integer: This is the NPCs Mind Level, used to calculate hits/misses with Mind attacks.

Body
---

Integer: This is the NPCs Body Level, used as above.

Spirit
---

Integer: NPCs Spirit Level.

HP
---

Integer: NPCs Health, which is affected by Body attacks. When depleted the NPC will lose the combat.

SP
---

Integer: As above for Spirit.

MP
---

Integer: As above for Mind.

description
---

String: Long description of the NPC. Should start lowercase, the engine will proceed this with "You see ".

bEvent
---

Bool: True if this NPC will trigger an Event (see Events for full event Trigger list)

Trigger
---

String: The triggering situation for this NPCs event. See events for trigger list.

Event
---

EventObject: The event object to be triggered.

Convo
---

Dictionary of Dictionaries and Strings: This is a doozy. The Iter engine supports conversation trees. This variable is where the engine stores this characters dialogue, and as such the structure must follow certain rules.

Here is a very simple dialogue 'tree':

    NPCDialogue = {
        "intro" : {
            "introtext" : "Hi, my name is Bob, how can I help you?",
            "none" : "I'm sorry, I didn't understand that.",
            "buy" : "What would you like to buy?",
            "sell" : "What is it you would like to sell?",
            "catalogue" : {
                "introtext" : "What would you like to see from our catalogue?",
                "new" : "We have no new items I'm sorry.",
                }
            "goodbye" : "Goodbye, stranger.",
            }
        }

Okay so it's not that simple.

The key is the cue, say that line of dialogue and it will be searched for from the Players input. So in the above example, if the player said "I want to buy something." the engine would see the word "buy" and make Bob say "What would you like to buy?".

The deeper levels indicate another dialogue branch, allowing for deeper conversations. Each branch(including the main one) needs to have the "introtext" key to begin on. The "none" and "goodbye" keys are also needed on the lowest level to be used in their respective instances (when a keyword is not found and when exiting conversation).

bAggressive
---

Bool: If this is True, the NPC will attack the player the second the player enters the one they are in. If false they will not attack.

Attacks
---

Dictionary of List of Strings: Much like the Pronouns Dictionary, this one must have consistent keys to allow the engine to use them properly. Here is an exaple:

    playerAttacks = {
	"HP": ["You strike out at the enemy,", "With a yell you batter your opponent with a series of blows,"],
	"SP" : ["You yell in an attempt intimidate the enemy,", "You sling a slew of insults at your opponent,"],
	"MP" : ["Summoning your inner reserves, you focus energy at your enemy,", "You thrust forward your arm, letting out a stream of energy,"]
	}

The List marked HP will be randomly pulled from when the NPC makes a Body attack, same goes for the SP and MP for Spirit and Mind. These strings are standalone and should begin and end as such.

Additional:
===

NPCs are known to be rather dimensional at this stage, and they will no doubt have more functionality added in the future.

Summary:
===

NPCs, although they have less variables than a Container, are much more convoluted and confusing to build. Their conversation trees alone can take lot's of work. And while currently the only way of getting an item off them is through killing them, you can also use Events to fudge the passing of objects. That said, as NPCs only currently support a single event, this is limited. This will be changed in the near future.