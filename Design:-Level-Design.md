These are design ideas and rules that need to be remembered when making levels and should be communicated to the player during the [Architect Gamemode](https://github.com/EarthOtherwise/tentativeGame/wiki/Design:-The-Architect-Gamemode)

# how architecture can be used in level design
Ideas from [Level Design Workshop: Architecture in Level Design on GDC](https://www.youtube.com/watch?v=XW7KvppTspc)

Most human spaces will organize themselves like this: an open space in the middle, seating around the edge, and then a wall of some sort making the boundaries of the space. The wall does not have to be a full wall, it can be a short wall, or a rise up to an elevated path. The main thing is that most people don't want other people walking behind them.

Ideally, the central space is either a path for people to use or an activity that people participate in.

Simple interlocking rectangles create a feeling of hominess and cleanliness while bumpy, greebled architecture creates a dissonance.

Think about how much weight youwant to convey. are things chunky and connected solidly? are they airy, light, and thin? Warm? Cold? Do they evoke feelings of an element?

Use things hanging from thin cords and flags to create a feeling of floating and airiness

# Nonlinear levels

[Designing Radically Non-Linear Single Player Levels on GDC](https://www.youtube.com/watch?v=CTBor4rhnQs)

## Define

Two ways to create nonlinear levels
1. create differenet paths to the objective (CS: GO)
* feels a bit more linear
* more tight control of the player
2. start with a big open space and then place various walls between the player and the objective (Hitman 2021)
* encourages exploration
* feels more non-linear

## Basics

1. Not too big. The map must be small enough for the player to explore all or most of it in a single run.
2. Not too small. The map must be big enough that the player has at least a certain amount of playtime in it. We know 1 minute is too little, figure out the sweet spot (perhaps use the 'go to far then pull back method' mentioned in the [Go To Far](https://github.com/EarthOtherwise/tentativeGame/wiki/Ideas#go-too-far)
3. It should be easy to understand the level. Use real world examples to make learning levels easier or perhaps a smaller level where they only have to interact with one portion of the level to teach it.
4. The start and exit don't matter that much due to how open and nonlinear the levels are.
5. Place down important strategic nodes. Safe spaces, targets, power ups (gear, weapons). Place these in such a way that you have to interact with the level design and entity design in order to do things
6. Sniping, vehicle play, and stealth and benefit from more open terrain
7. Close range, twitch shooting, and trap gameplay benefit more from closed in terrain
8. You can use living things (people, animals) to create living walls where you don't want the player to go.

### level types

These all assume that the player starts in a safe space and goes into a danger space.

1. Safe in the middle with danger and powerups on the left and right so you have a natural choice. This creates action like Safe->danger->safe>danger as they go back and forth between the two sides. This can be inverted and use one way areas in order to have the player hop back and forth between safe zones. It could also be that the second big safe zone is unavailable until later.
2. concentric: the outer path is safe and the inner path is dangerous. encourages keeping the player on the outside, scouting until they take a single route into the center to get the prize. This can be inverted for escape style maps where you're safe in your little zone but you're trying to get out.
3. Nodes of safety in a dangerous world: encourages scampering from node to node through the danger zones. This can be inverted for a more open world feel where each zone of danger can be tackled one by one at the player's discretion.
4. Field. Safety on one side and danger on the other that ramps up. Encourages probing the enemy's defences from a place where you've already overcome the danger, slowly working your way into more and more dangerous areas
5. Multiple objectives are very far away from each other. Good for having the player traverse the entire map. Good for showing off shmovement or making them feel exposed and under threat at all times

## Issues and how to fix them

1. Your non-linear level feels too linear: Either open up more space and paths or go hard on a linear design for that portion with good, specifically designed pacing.
2. You're trying to make the player do things a certain way: Don't do that, you're making something nonlinear on purpose, let the player win their own way so long as it's fun or interesting
3. The map is too uniform, you're doing the same stuff over and over: Try picking a unique layout and theme that lends itself to doing different things at different times
4. The player feels like they can't change what's going on in the level because the systems are going haywire (everything is on fire, guards are running around like chickens): put the player in a position where they get to decide how the map changes in important ways. Make it so that systems don't snowball or spiral.
5. Players feel it's random or empty: communicate what does what. NPC's run to alarms and trigger them to call in more enemies, they don't just spawn.
6. not enough gameplay: give the player more tools. Tools to move the npc's around, companions to move around with, stealth sections, more places where they can kill dudes
7. If what's missing is grand cinematic moments in gameplay, tight pacing, or well defined challenges, then this type of map design isn't the correct choice. Linear maps do those things much better than open maps

# cognative maps

ideas taken from [Stop Getting List: Make Cognitive Maps, Not Levels on GDC](https://www.youtube.com/watch?v=Q1Tczf8vxCM)

A cognitive map is basically just reference locations we keep in our mind (home is north-west of here) rather than just rote memorization of routes.

People use 5 elements to mentally map their areas, we'll go over them
1. paths
2. landmarks
3. districts
4. edges
5. nodes

## paths

* A linear space that directs movement
* A dominant feature
* Use clear paths (not just places the player can go, but actual paths from somewhere to somewhere else) in order to catch players that don't know what to do next and direct them towards something they want

## landmarks

* a local, memorable feature
* Good at orienting players
* If a player is somewhere new, but they can see an old landmark, it allows them to reason where they are relative to where they have been. This is extra good if the landmark has a clear front and back to help the player know exactly where they are.
* giant creatures aren't landmarks because they don't offer a stable reference point. They're more like paths, in that they can lead the player to new areas.

## districts

* a region that's identifiable by characteristic or quality
* think suburbs, docks, farmland, forests, market areas, etc.
* districts have edges
* there are often many paths through districts
* there should be at least one landmark per district
* there can also be landmarks at the edges of districts

## edges

* gates, walls, cliffs, borders, spots where forests meet plains
* for characters that can fly and climb and do that a lot: overhangs, ceilings
* Hard edges and doorways through the edges are important points in a mental map

## nodes

* a convergence of paths: intersections, transit hubs, places with lots of ways in and out

## auditing your levels and looking for these things

* you should be able to clearly identify paths, landmarks, edges, nodes, etc.
* if at any point you say 'that MIGHT be' then it's not clear enough, clear it up unless ambiguity is the point
* create these things with intentionality, and create the negative space where they don't exist with intentionality
* draw a map using only these elements. Notice dead spaces
* if, in your story, in your quest design, one of these important things isn't important, then you fucked up. Make a quest that uses it, or tweak a quest to do so