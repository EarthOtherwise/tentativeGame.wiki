This first section comes from [The Simplest AI Trick in the Book on GDC](https://www.youtube.com/watch?v=iVBCBcEANBc)

Reaction time: If an AI is waiting at a doorway for an enemy and an enemy come in, the AI will fire after 0.250 seconds, or a quarter of a second. This is human reaction time. Hearing is something like 0.150 seconds.

A go/no go reaction, so you have to make a decision about if what you're going to do is the right call, that's 0.4 seconds

### blackboards

a blackboard is a store of information about the game world that all AIs can reference

This contains things like where the player is, what time it is, etc. This is so that each AI isn't checking this stuff individually and any and all calculations can be made once per frame or even less often. After all, most AI don't need to know the player's exact location, close enough is close enough.

you can have a global blackboard for universally needed info. Then perhapsy entity type specific blackboards, then maybe individual specific blackboards if individuals really, REALLY need to know something specific

you could even do LOD for blackboards, where idiots only need a blackboard that updates every 5 seconds.

