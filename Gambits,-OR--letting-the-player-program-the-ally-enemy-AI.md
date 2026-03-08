in FF 10 you can do gambits, which is basically like a tier list of things you want your AI companions to do

Basically worked on a trigger system: If X then do Y

You can get more and more specific X's and Y's as you go through the game

Example: If Ally Health < 20% then Cast Heal on Ally

This can be broken down further: If [Ally/Enemy/Self/Player] [Health/Mana/Stealth/Effect] [<, <=, =, >=, >, !=] [X percent] then [Perform action] on [That one or someone else]

So we have a Gambit class Which contains Six slots, one for each thing, and pointers to the action and the target
The gambit will live in an ordered list of gambits. Each during combat, each time a gambit is finished, it will trigger a search to look for the next gambit to unleash