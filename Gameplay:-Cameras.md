# Third person fixed camera

# Third person dynamic camera

cast whisker raycasts from the camera along its view equal in length to the distance to the player. When an object bumps into these whiskers, move the camera the other direction in order to make it less likely that the character will be occluded

These whiskers can be toned down by making it just a circle around the avatar

perhaps allow these to be changed in a setting

If an obstical is detected by a whisker but the player is trying to swing the camera toward the obstacle, then interpolate the camera closer to the player earlier so that the camera isn't snapping forward once the obstacle is in the way

If multiple things are trying to move the camera, give them a priority and satisfy the highest priority first, then see if you can satisfy anything else

Since we don't need to zoom in for narrow columns, perhaps the wiskers can be used to calculate the angle of occlusion and how much occlusion is allowed should be a setting

to keep the camera outside of anything solid, we can cast a sphere collision box around it and push the camera outside of those things, favoring certain directions (like toward the player) especially if the player is trying to swing their camera into a wall

you can determine how to avoid an obstical by checking to surface normal to see if it's a wall or floor

# First person camera