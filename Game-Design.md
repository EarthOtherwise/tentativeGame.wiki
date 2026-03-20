[Tutorials](https://github.com/EarthOtherwise/tentativeGame/wiki/Tutorials)

[Ideas](https://github.com/EarthOtherwise/tentativeGame/wiki/Ideas)

[Balance and Imbalance](https://github.com/EarthOtherwise/tentativeGame/wiki/Balance-and-Imbalance)

[Turn Based Tactics](https://github.com/EarthOtherwise/tentativeGame/wiki/Design:-Turn-based-Tactics)

[Bosses](https://github.com/EarthOtherwise/tentativeGame/wiki/Design:-Bosses)

[Juice](https://github.com/EarthOtherwise/tentativeGame/wiki/Design:-Juice)

[World Generation](https://github.com/EarthOtherwise/tentativeGame/wiki/Design:-World-Generation)

[Solving Problems](https://github.com/EarthOtherwise/tentativeGame/wiki/Design:-Solving-Problems)

[Creating Puzzles](https://github.com/EarthOtherwise/tentativeGame/wiki/Design:-Puzzles)

[Making A Game More Strategic](https://github.com/EarthOtherwise/tentativeGame/wiki/Design:-Making-A-Game-More-Strategic)

[Holistic Level Design](https://github.com/EarthOtherwise/tentativeGame/wiki/Design:-Holistic-Level-Design)

[Re-framing Design Problems](https://github.com/EarthOtherwise/tentativeGame/wiki/Design:-Reframing-Design-Problems-in-Order-To-Achieve-New-and-Unique-Results)

# PROJECT SETTINGS

create and use a custom icon for the game's .exe file: Project settings->application->config-?default Icon

change the loading splash screen: Project settings->application->boot splash
set the main scene so that the main menu loads up: project settings->application->run->main scene

change the name of the game: project settings->application->config->name

localize the name of the game in different languages: project settigns->application->name localized

default to full screen: project settings->display->window->mode

custom mouse cursor: project settings->display->mouse cursor->custom image

->also change the custom image hotspot and tooltip position offset (if you want to [you do])

GAME SYSTEMS I WANT TO ADD

architect mode

-building rooms

-building houses

-build items

--an extrinsic reason to build an aesthetic, interesting, and different thing (make sure that optimal play is fun and looks good)

--everything you build is a puzzle with multiple correct answers (like a game where you can build the fastest factory, or the one that takes the least materials, or the one that does the job the best)












# CAMERA STATE MACHINE

- third person state, looking at the character's head

- third person aiming state, looking over the character's shoulder in the direction of fire

- first person state, looking from the point of view of the character's eyes

- personal vehicle state, looking in the general direction of motion, trying to frame the character in the lower third of the screen

- horror game state (old style), jumping to a series of completely fixed positions while the character moves around

- horror game state (new style), jumping to a series of fixed locations but able to move to keep the character in view







# CLEANING AND RENOVATING A LOCATION/OBJECT GAMEMODE

-buy, get given, do an archeology, dig in the trach, find a cabin in the woods, find an underground lair

--1 access the item, remove curses, guardians (ghosts?)? combat, puzzles

--2 observe the mess, look at all the enviromental clues to tell you about the building and its properties (such as magical properties of each room), also observe its location for more magical properties, trade locations, and places to aquire items or materials you may need

--3 remove and recycle debris. perhaps use wooden items as firewood? reforge metal? find hidden treasure?

--4 fight off bandits/animals/debt collectors (trying to collect on the debt of the previous tenant)

--5 find weaknesses in the bones, figure out if it's load bearing, if it's not it can be demolished, if it is it needs to be replaced

--6 clean the dirt! finally! Scrub the floors, walls, and ceiling, windows, columns, pools, patios, staircases, fireplaces and chimnets, skylights, elevators, dumbwaiters, balconies, wardstones, living crystals, bound elementals (like the fire from howls moving castle), sacrafice rooms, dungeons, computer cores, kitchen sinks, shield generators, power generators, furnace rooms, water heaters, HVAC systems, holodeck, hospital room, classrooms, potions room, dueling room, training room, archery/firing room, the gunnary deck, the captains cabin, the armory, the blacksmith, the carpenter's shop, the greenhouse, the sails, the balloon, the broom cupboard

--7 decide if you want to keep it or sell it

--7.1 finding a buyer, then haggling








# TECHNOLOGY AND DEVICES

-keep as much physically linear as you can

-pistons are fine. they're powered by either electricity or magic

-trains work on maglev

-chains either only work in straight lines or have to be polarized and run through a special box which uses copper wire. pulling on one side induces currents which pull, realign, and pull again the chain around corners. this is solid state

-buttons exist

-levers are linear rather than turn

-pivots DO exist, but can only turn things up to 180 degrees from resting

-pivots are mostly restricted to animal-like constructions, like mechs

-elastics exist. they have a max force, and a max speed, no matter how big or powerful they are






# HACKING GAMEMODE

- traversal via nodes

- knowledge of the system give you advantages by opening doors (such as finding emails about security flaws, or just reading the owners manual)

- create your own hacks and quickhacks

- everything is online and broadcasting because reasons, this means that everything is unsecure

- messages travel via AI bots that physically take messages from one place to another, meaning you can intercept them and read the messages in real time

- because things have to move from machine to machine over wireless, this means that there are big crossroads in the real world where lots of things have to go through because they cast a big net

- giant antennas determine the range of the wifi, and thus how far a message AI can jump

- hacker map mimics the real map, but mountains represent poor ping, so high traffic areas would be rivers in valleys while poorer parts of the city would be on mountintops






# PIRATE GAMEMODE

-go around raiding banks, other pirates, ancient ruins, merchant ships, etc.

-bury that treasure, creating pirate maps

-do jobs for various countries (destroy ships that are the enemy of that country, etc)

-wait a certain amount of time, then go back for the buried treasure

-the map can be stolen by other pirates, treasure hunters, etc, and the pirates have to get it back because without the map the treasure just won't spawn

-maybe the maps are magical, and only with them will the treasure spawn at all

-but after a certain amount of time (long after the pirates are dead) the magic wears off and the treasure becomes available

-monsters love treasure, and they'll dig it up and hide it in their dens sometimes (they can get through pirate treasure magic), but they leave an obvious trail





# WEATHER

-rain/thunderstorm

-snow/blizzard/instafreeze(like in 'the day after tomrorrow')

-wind/hyperwind

-tsunami

-meteor strike

-foggy/ground thunderhead (lighting in the air at ground level)

-air full of dust/choking clouds

-ash thunderstorm/firestorm/superheated air/pyroclastic flow





# DAY/NIGHT

-based on the idea that nothign can fully rotate, so the planet is just flipping back and forth

-planets get a max of 180 in each direction just like everything else, meaning it has to 'shake' like a person looking over each shoulder

-dawn (you can have 2 dawns in a day)

-dusk (you can have 2 dusks in a day)

-day

-night

--night is dark, like pitch black; you can move around without being noticed

--dawn and dusk have the sun in people's eyes. approach from that direction for less detection (unless you cas a shadow on the person's face)

--in deserts, days are super hot and nights are super cold, but dawn and dusk are reasonable temps





# SEASONS

-based on how much light the area gets

-summer

-winter

-spring

-fall

-false fall/spring (if there's a mild cold period between 2 summers or a mild warm period between 2 winters)

-rainy

-endless day

-endless night

--each season has its own crops for farming

--each season has animals that are more or less active





# GOD MODE

- build landscapes

--forest building tool

---allows you to change the density of each type of plant

--mountain building tool

---allows you to create different types of mountain ranges, explaining what geological events create what kind of mountains

-build animals/people

--specify what they eat

--where they tend to poop

--mating habits

--social structure

--lifecycle

--tool use

--structure building

--language

(you can also do the stuff in the architect mode, but without limitations)





# RESOURCE GATHERING (this feeds resources into the architect mode)

-make cutting down trees interesting (rhythm game?)

--above grown civilizations

--above ground ecosystems (with giant monsters, of course)

-make mining stone interesting

-make collecting ore, coal, etc interesting

--shallow, deep, and abyssal caves

--ancient, buried cities

--underground civilizations

--underground ecosystems (with giant monsters, of course)

-get something out of the water

--shallow, deep, and abyssal waters

--ships, treasure, and sea floor resources

--underwater civilizations

--underwater ecosystems

-get something out of the air

--low, medium and high atmosphere

--high flying ecosystem (with giant monsters, of course)





# TYPES OF AI

-entities can be made up of a single unit, or multiple other entities

-Fight(agression)/Flight(cowardice)/Freeze(curiosity) determines the response to surprise events

--Fight = attack first for X rounds where X is Fight - second highest response, then do that

--Flight = run away for X rounds where X is Flight - second highest response, then do that

--Freeze = stop and assess (perhaps going into stealth) for X rounds.

-crowd AI determines how non-combat crowds act until a surprising thing happens. Crowd AI also handles Flight and Freeze responses

-swarm AI is for groups who are dumb. They just move into attack range for all members and do basic attacks

-tactical AI is for intelligent groups that attack together

-*Group cohesion is how often members of the tactical team will syngize with each other and attempt to set up combos

-*Tactics is how tactical they'll be (flanking, lanes of fire, avoiding friendly fire, etc.)

-*Tactical groups still have cowardice and curiosity, meaning they can be made to flee or negotiate after a certain amount of time or by either raising fear(cowardice) or lowering aggression




# TRADE/REGOTIATION (draw steel)

-if you figure out why the person you're talking too won't give you what you want, you get an advantage

-appealing to a character trait (motication) gives an advantage

-if you step on something the npc doesn't want to talk about (pitfal), things get harder

-every npc has interest and patience. patience is number of allowed attempts. interest is default outcome if all attempts are used. 0 is "no, and now I'm going to fuck you up because you're so bad at arguing"

--1 is flat no; 2 is no but i'll give you a little somethign; 3 is yes but i'm holding something back; 4 is flat yes; 5 is yes, and i'm going to add something more

--if you fucked up and interest reaches 0 before patience runs out, that's still a fail and negotiation ends

--good arguments make interest go up, but not patience

--patience can be made higher by appealing to their desire to stay: paying them to hear more, negotiating during a feast, etc

--getting caught in a lie makes things harder




# NEMESIS(shadow of mordor/war)

-defeated enemies have a chance to come back stronger

-defeated enemies gain things like scars, new armor, etc

-defeated enemies that return are immune to the weakness that defeated them

-enemies that defeat you gain ranks in their organization




# REPUTATION(should have been in cyberpunk2077)

-there are organizations like police, fire fighters, government, gangs, clubs, etc

-people have reputation with these factions

-gain reputation by doing thigns for them

-lose reputation by doing things against them, failing to do things for them, betraying them, or helping their enemies (in a way that can be traced to you)

-high reputation gives you access to secret items, faction shops, higher requests, and more access to the organization's information network

-low reputation gets your tires slashed, you threatened, those you associate with targeted, kicked out of shops, and eventually a kill on sight order put out, and even hunters being sent after you




# DISGUISE/CLOTHING SYSTEM (hitman)

-restricted areas have a dress code (not just high security areas, but night clubs and gang hideouts)

-liutenants can see through disguises

-organizations can have uniforms, meaning you can act in the name of an organization by wearing their clothes

-you can pretend to be a specific person by taking their specific clothes if you meet with people who have never met them before (the detective in the mansion hitman level)







# MAGIC

- magic is alive, this means that magic can change and have unexpected effects

-- enchanted objects can be scared, just like animals

-- even spells can be scared

-- magical buildings too. they can also get angry

- the longer magic is around the more alive it is. the more powerful the spell the faster it gains sapeince

-- a little pop out panel in the UI where you can draw a magic circle to cast a spell

-- this 2d spell creation system also works if you place

- specific shapes imbue areas with magic. To do this, a center must be defined, as well as each vertex. Then, based on how filled in the shape is and what block is doing the filling, an amount of magical focus will be imblued. For example: a pentagon might imbue that room (the space within the pentagon) with water nature [it also makes the defined center block a kind of water 'magnet']. If the center and corners are made of spruce wood, then the walls will be checked for how many spruce blocks are in them (on layers equal to and up from the center block equal to the length of the shortest side) So if the shortest side is 15 blocks from vertex to vertex, then it looks for walls 15 blocks up (counting the center layer as block 1)

- magical items will make themselves more and more difficult to find and use as time goes on, faster the more powerful they are. this is because magic items want users to prove they are worthy

--for example, libraries, armories, and ingriedient storage areas will become dungeons with the more powerful items guarded by magical guardians that the items themselves summon from the ether, or behind puzzles

--attempting to place powerful or old magical items in easier to reach places will activate a contest of wills between the item and the person. This might result in the user dying, the item teleporting away to somewhere safer, or the item leaving the ownership of the person and taking themselves to someone or something they deem 'worthy'

--when this happens to buildings then they become harder to reach, more convoluted and non-euclidean on the inside. 

--locations will also become more attuned to their purpose. greenhouses will grow more plants more quickly, libraries will 'gather' new books and will get better at directing people toward the books they want (though they won't make the journey easier), armories will gain new and more pwoerful weapons, fortresses will gain more defenses and try to keep people out

--it's basically like all magical things level up over time and gain new abilities that make them better at being what they are.

--this ties into the cultivation system, where items/plants/and animals become more sapient and more powerful by absorbing energy and raking up their golden core

--at a certain level of sapience, inaminate objects like books, buildings, and weapons, will start fighting and eating each other to gain power. They can do this by directing their guardians (such as gobling, spirit beasts, ghosts, etc.) to attack the location, grab the loot, and bring it back.

--however, outside their domain, inanimate objects (buildings, books, ect.) will attempt to keep a low profile because they prefer secrecy, so the guardians which are sent out tend to be small thieves rather than big monsters. 

--magic buildings in particular, will use disasters or summon disasters to destroy the area around them so that they can eat the rubble without being noticed.

- the more simple and singular the magic effect is, the stronger it is. A wand of fireball will make a fireball that's bigger and more powerful than a wand that can make fireballs, magic missiles, and freeze stuff

- magic has constructive and destructive interference based a little on chinese elements. wood generates fire, controls earth, harms metal, and weakens (non destructively) water. So if you wanted to make a magical sauna, you would start with a water rain spell, then use wood to weaken the water into mist and fuel the fire. if you used metal you would create more rain and harm the fire, so you use rocks which weakens the fire a little, so you use more wood or use the current wood to control the earth so it doesn't disturb the fire as much

- you can use particularly old, powerful, or saturated elements as either focal points, catalysts, or fuel. So, if you have an earth formation you might put a powerful earth item at the center to focus the energy, put special sand on the ground as a catalyst to make the magic more potent, and then stack special rocks around the outside that will turn into dust as fuel

- 'magic' can also be done via a contract with magical creatures. These are just regular contracts though, not magically enforced contracts, so you're just paying magical creatures to do shit for you

- why do harry potter wizards use brooms? old pagan fertility rituals. Perhaps it can be changed out with a staff? Then disguised as a broom?

- on harry potter wizards living in their trunks: nope. A trunk can be bigger on the inside, but it doesn't want to be lived in, so once it's big enough to be an apartment, it really doesn't want that, because it's a trunk, so it'll destroy anything that makes living inside it easier and will get pissed off if you try

- harry potter tents work as seen though, but the fabric makes it so that you can't make crazy shit inside, but you could live out of one.






# MAGIC ITEMS AS THINGS YOU GIVE THE PLAYER

- trophys - things that have simple gameplay increasing effects but don't change how they play, like a +1 sword. make these a trophy that they win for going on a quest. tell them about this before they go on the quest so that it's a thing they're working for

- gifts - stuff found in random dungeons. this should change how the player plays. since there's not anticipation, a basic +1 won't make the player care about this at all, so it has to be something that changes how they play

- catalyst - an item that causes a moral dillema. Using them costs something. something that the player might not get back would work very well. for example, a cheerfull little sunbeam that is your friend but can be sacrificed to hurt your enemies and heal your allies. ideally, there's only one at a time of these on the table. another example, a ring that gives you a simple magical effect, but when you go down turns you into a powerful monster who will hurt both friend and foe. make sure that it's never a generally good or bad thing that this happens. never kill someone important with it, but never solve a party's problem with it (going berserk) either

- props - just set dressing, not really important, can be used cleverly in one very specific situation, like chandaleer, but not often







# MORAL DILEMAS

- don't make them easy by making one correct

- think tuvix. do we kill one person to potentially bring two back? is killing ever justified?

- drugs. a person is deliberatly ruining their life with drugs. the dealer isn't a bad person and says that the user is an adult and should be allowed to make their own decisions. the user doesn't want to stop or go to rehab, no seeing their drugs as a problem even though they live in poverty due to their addiction.

- a man is crippled, he wishes to die. the doctor took an oath to do no harm and will not kill him. there is a treatment which might make it so the man can live a relatively normal life, but it's against the man's religion, if he took the treatment he would be ostracised from his social group. another person makes the argument that once the man is dead there can be no turning back, while if he's alive then maybe he might do more good in the world








# HUNTING/TRACKING (red dead redemption 2)

-you can choose to 'hunt' any animal you've already seen or be informed of

-when you start a hunt, at least 1 of these animals will be spawned

-traces of their existence will be spawned in around where they are

-clues will be spawned in about where they will go next or where they have been and what they have done

-if you learn about the thing you're hunting you can learn to lure it to a location

-things you're hunting might have bodyguards







# OPEN WORLD

- use landmarks, sightlines, to direct the player toward points of interest

- the highest point you can see in the general area is either something interesting, or a good vatange point to see a couple interesting things

- paths and trails that lead toward interesting things

- npc's either rushing to see an interesting thing or talking about an interesting thign

- quests that have you going to interesting places

- use pops of colour, flashing lights, smoke pillars to landmark areas. a shining neon sign in the dark depicts a good place to go

- use digital/spiritual/magical space as a way to landmark things as well. 

- chop areas up using rivers, trains, long buildings you can't get into, etc.






# CULTURE

- wizards that talk about magic like programmers talk about code. They have absolutely no faith in it and they're always complaining about other wizards using non-standard spells, improper protections, etc.










# GAME YOU SHOULD BE ABLE TO RECREATE INSIDE THE GAME - things you would need to do it

- golf - take turns, create golf courses, smallest score wins, specify that to succeed at the current level you have to get X object into Y location, specify that object X and only be interacted with in way Z

- mario kart - create tracks, drift, auto steer, auto go, boxes you can hit, randomized items in a limited slot

- portal - create puzzle levels, portals, portal gun, drop box on button activates button, light walls, slippery gel, bounce gel, push you along columns

- legend of zelda - limited items stored in extradimensional space, light reflection puzzles, buttons that you can hit with arrows or a boomerang, hookshots that only hook onto specific blocks

- halo 1 - guns, level creation, custom skybox creation

- bioshock - running water that never fills up, injectables that give you magic

- mass effect - dialogue system, guns without ammo

- metal gear rising revengeance - chopping things in half system, 

- persona 5 - dialogue choices, date system where things change or happen on certain days, blocks of days can be specified as doing a particular thing, relationships have goals to level them up

- tony hawk - boarding, grinding, S-K-A-T-E, do X trick to succeed, do Y trick in Z area to succeed, 

- madden - have 'plays'

- cod - dolphin dive

- battlefield - 200 players in a single server

- fortnite - stripped down building mechanics

- batman: arkham knight - 

- civilization - allow the map to be representative and for things to not directly interact with it, place down cities, have natural disasters happen, 

- hollow knight - 

- metroid prime 4 - 

- jet set radio - wall riding, grinding on everything, jet boost, 

- minecraft - turn off gravity on blocks, place 1 block at a time, restrict biome size to small

- - minecraft building stream - forbidden blocks, allowed blocks, group blocks by [palette, use, TAG, etc], highlight blocks that appear in [more than, less than, equal to] X groups, set individuals to survival/creative/spectator, create unique area, restrict building of person to specified areas, allow people to colaborate and build in each others areas (global and local), set block group that can be used in area, 

- homeworld - set individual ship ai, group of ships ai, overall enemy player ai

- soul caliber (fighting games) - a round system, a tag out system for 3v3

- slay the spire - teleporting from location to location using a map

- poker - draw cards, deal cards, have a hand, discard cards and draw new ones, bet, reveal hand, a ranking of hands, how to deal with ties

- monopoly - 

- ticket to ride - 

- catan - tiles that can be arranged and rearanged to create a board

- hades/other roguelikes - semi-randomly generated level, semi-randomly generated enemies, items that exist only for the run, items that exist outside/above the run, story that progresses based on finishing runs

- shadow of the colossus - climbing on monsters, a beam of light points you to the next monster, an attack that always causes unconciousness, teleporting the player character to the starting zone, horse calling mechanics

- rock band - create your own tracks, press buttons at the right time, hold down one button and press another at the right time, keep buttons held down for the right length, have different levels/versions of tracks

- prince of persia - be able to rewind for x seconds, seconds refil to max if you do a thing

- sekiro - parry attacks coming at you, parrying enemy causes them stagger, them parrying you causes stagger, when staggar gauge fills then instant kill, this only really works if some enemies can be killed easily and quickly, special weapons like shuriken or axe which negates certain enemies (like shield guys), grapple mechanics

- titanfall - call a titan after you achieve something, titans arrive inside a shield, when a titan goes down, the pilot is launched from inside; when you lose you have to run to an escape point; when you win, chase the enemy off the map;

- final fantasy tactics - be able to change 'job' at will, jobs are unlocked based on levels in other jobs, job points and experience points, job points are used to unlock new moves in the job, limited inventory, ability inventory for main, secondary, counter, accessory, passive

- total war - create buildings in a city, buildings allow the building of units, units are under a general, generals can only command a certain number of units; generals, when they die, might come back; long victory conditions; short victory conditions; control units of similar creatures; out in the open fights and seige fights; overall economy using gold, magic stones, etc; each faction has a gimmick; individual generals within a faction might have a gimmic; negotiation screen where you can trade, coerce, subsume, threaten, and declare war;

- undertale/deltarune - killing everyone in a level means that random encounters no longer spawn; various triggers which trigger differnt dialogue; puzzles; non-lethal fighting; turn based combat, real time out of combat;

- paper mario - do a little minigame for the attack to go right, from press a button at a certain time, to mash quickly to get a thing off; turn based combat, real time outside combat;

- thief - light and darkness changes visibility; walking on glass causes more noise; what shoes do you wear?; what clothes do you wear?; water arrows that put out torches; rope arrows that let down ropes; 

- league of legends - 

- overwatch - teams of 6 where each person much choose from a unique roster and there can be no duplicates, sub-game-modes such as capture the flag, push the payload, team deathmatch, free for all deathmatch

- resident evil - enemies can come back once they're dead

- splatoon - the goal isn't to kill the other player, it's to paint the battlefield your colour, turning into a squid and swiming through your ink

- basketball? - 

- football? - 

- soccar - 

- tennis? - 

- badminton? - 

- races? swimming, running, biking, triathalon - 

- visual novels - no gameplay, just screens of text

- tetris - 

- dave the diver - have there be a day/night cycle where the game is different for each; harpoon; collecting fish

- hunting game - track animal tracks; find poop; being smelled by the animals; using an animal call, killing the animal???; getting the parts from the animal; bringing the animal back to your truck;

- platformers - fine tune the traversal mechanics; turn on and off traversal mechanics based on the level, zone, or what the player is touching; 

- monster hunter - really big monster roaming about in a semi-open-world level, eating other monsters and generally doing its thing; you find them, track them, maybe set traps, then start the fight; then it's just a boss fight with a really big monster; limb damage; climbinb on the monster; doing your rotation; doing your combos; ranged attacks have a critical distance; fight the monster long enough it goes into a second phase; beat it and chop up its parts to make better armour and do it all over again

- friday night funkin' - a rockband dueal where each bit of score pushes the enemy toward their end and then you win when it gets to their end

- buckshot roulette - you cound the items that go into the bag and it's all about playing the numbers, but there are enough items that you can practially always guarentee yourself a win

- backpack rat - fight based on the stuff in your backpack, each item giving you a different thing to do in the game. each item is basically a card and you get your entire hand at the same time. they also have adjacency bonuses

- super smash bros - you're in a level and your objective is to knock the other players out of the level. each time you hit them they get launched further away or they pass out like in gang beasts, making it easier to get them out. they can dodge and maybe parry your shit tho

- match 3 game - 

- sudoku - just put it wholesale into the game, also try 4x4 grids for easier stuff as well as the 3x3 grids

- squeakross - just put it wholesale into the game

- endless runner - just keep runing; spawn procedural obsticals; give powerups; have different zones; have 3 or 4 endings for how far you got

- slice and dice / dicey dungeon - roll dice; based on dice perform actions; try to win

- xcom - timers to push players forward; abilities which reward acting quickly with bonuses; abilities which reward being surrounded by enemies with bonuses; 

- city skylines - way to take in water; generate power; create residential, industrial, commercial zones; create roads; sky roads?; underground roads?; public transport; poop removal; trash removal; the ability to drop meteors, do floods, earthquakes, maybe the crust cracking open, tornados, fun and funny natural disasters; the ability to make a poo lagoon or a poo mountain;

#### if there are two main ways of playing your game (lethal and non-lethal) and you give the player a bunch of abilities, most of them (expecially the coolest ones) had better be useful for both playstyles

# Rebellion in games

Idea from [Chairs as a form of protest in video games by The Examined Game with Steven Lake]

people like to rebel against what they're expected to do, both explicitly and implicitely. It's good to give the players the ability to do this. To sit down and stop the action moving forward. To watch a concert that supposed to be distracting the bad guys instead of snooping around and solving the case.