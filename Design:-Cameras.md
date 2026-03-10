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

The camera shouldn't be inside something solid

To avoid clausterphobic feelings, you should pull the camera out when you're looking down on the character

you should start bringing the camera in when you approach the ground, rather than waiting for the camera to hit the ground and then moving in

instead of hitting the ground and then pushing in to the character in order to look up, why not hit the ground and then tilt the camera there in that spot to look up, framing the character at the bottom of the screen rather than in the center?

if the character passes through a sandfall, or a waterfall, or a mirror into a mirror realm then the camera shouldn't just snap in there. you either need to fly the camera through as if it were the character, or snap to another angle. If you do a camera cut, there has to be a deadzone of time where the controls act as if you were still in the previous camera shot

If a camera cuts then you should have a recognizable landmark in the shot you cut to, ideally something that was on camera and recognizable from the last shot

do not violate the 180 degree rule when cutting a camera, this counts for going through stuff and also for transitioning from cutscene to gameplay. If the character is on the left, the character should still be on the left after you cut, not on the right

when approaching a cliff, the camera should automatically start looking down the cliff. Or up the cliff if it's up.

If a character is flying, jumping, etc. then it's important for the camera to be aimed in the general location of where they will land.

if there are multiple things that have similar priority for being looked at all in close proximity to the character (such as if the character is surrounded by enemies and the character is bouncing back and forth between them fighting) instead of trying to focus on each enemy individually as they become a target, just pull back a bit so that the player can see the general location. maybe find a point between all the high priority things to look at and look there.

If the player has just moved the camera, turn off or minimize how much the cameraAI can move the camera for a while afterwards

After the camera AI has moved the camera in response to a stimulus, do not allow that same stimulus to move the camera again (for a bit, maybe, like, 2 mins or something)

if you let the character walk around while letting the camera elastic band toward them slowly to smooth out the camera, make sure that he character can't run off screen no matter how fast they move.

people get motion sickness if the camera moves too fast. you can mitigate this by increasing field of view or by pulling the camera back

have a setting for maximum zoom speed to alleviate some motion sickness

a setting to turn off camera bob when moving

The camera should not abruptly start and stop moving when a character jumps. make that shit smooth, maybe using some tweening to make it juicy.

If you're going to do a very fast camera movement (like going from showing someone entering a room to behind their head) then it might be better just to cut. Try setting a maximum rotation speed, velocity, acceleration, etc. for the camera. Then a maximum time for movement. If that maximum time is exceeded, then just cut.

as you approach the limit of how far you can look up/down, slow the camera down, don't just stop them. This way it's not abrupt.

# First person camera

Fixed point tilt (so you look down straight into your torso) or arm tilt (so the camera tilts on a little neck so they can look down the front of their shirt