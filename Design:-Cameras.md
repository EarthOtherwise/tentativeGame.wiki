# All Cameras

Many Ideas taken from [50 game camera mistakes on GDC](https://www.youtube.com/watch?v=C7307qRmlMI)

FOV settings

# Third person fixed Camera

You have to make sure that the player can see the avatar no matter what

The third person fixed camera can be fixed relative to the player, so it could make it so it's always looking at the world at a 45 degree angle. You can effectively put the camera on a track and then go to a spot near the player to keep track of them

# Third person following Camera

Follow Distance Setting

Where the camera is looking setting (at the character's head, feet, in front of them)

How quickly the camera locks onto where it should be looking, like letting a character get to the end of the camera space before following them
* this might have tweening as discussed in [juice](https://github.com/EarthOtherwise/tentativeGame/wiki/Design:-Juice)

Maybe it can see through walls a little bit

Can be used to peak around corners or over ledges without putting the character in danger

Cameras can be more or less dynamic. Dynamic cameras will move on their own while static cameras will only be moved by the player deliberately. The [Super Mario 3D World](https://youtu.be/fXEprNyYzdY?t=4210) camera is fairly static.

X and Y camera offsets can consistently frame the player from a different angle

don't let things get in front of the camera

Narrow columns don't need to have a zoom in, since they'll be out of the way almost immediatly

# First person camera

Fixed point tilt (so you look down straight into your torso) or arm tilt (so the camera tilts on a little neck so they can look down the front of their shirt