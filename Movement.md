MOVEMENT TYPES
- crouch walking/sneaking = low profile and low noise, but uses the same stamina as jogging
- crouch 'running' = faster and louder than crouch walking but with a low profile. uses much more stamina
- sliding = faster than crawling, but you have to be moving at a sprint or dash
- dashing = short runs that abruptly stop. maybe you hold the dash button for a certain time and a ghost goes out in front of you showing where you will stop? good for getting around corners?
- walking = low noise, low stamina, but slow - characters will start walking when you press a direction from a standstill but will quickly move up to jogging
- jogging = medium noise, medium stamina use, default speed
- running = high noise, high stamina use, the fastest you can move for a long time
- sprint = very high noise, very high stamina use, can be used longer than a dash, but can't consume the full stamina bar like running can. get tired fast(ish)
- roll = used to recover from long falls, minimizing damage
- dive = used to get deeper underwater faster and with less stamina than just swimming down
- slow/medium/fast/sprint swimming, just like on land
- low/medium/fast/sprint flying, just like on land
- gliding = fairly fast movement but with minimal stamina cost. the tradeoff is that your altitude is constantly going down
- swinging = same speed and stamina cost as running, but way cooler
- grappling hook = like dashing, but in any direction and with distance limited by line length and shot strength
- vaulting = get over anything up to chest height in a single move. automatically done during run, sprint, and dash moves
- wall running = same stamina cost as sprinting but speed of jogging. useful for getting over gaps that have a wall nearby, such as getting from balcony to balcony if they aren't jumpable
- climbing = same stamina cost as running, used to climb vertical surfaces
- wall jumping = faster than climbing for basically the same stamina cost. perfectly timing your jump input with when the character hits the wall propells you faster and higher at no extra cost










DOIING COYOTE TIME FOR JUMPING
-create a bool canJump;
-canJump is set to true when you hit the ground
-canJump is set to false after you have successfully started jumping
-if canJump is false and the jump button is pressed, jump will be buffered based on the buffer settings and if canJump turns true before the jump is unbuffered and jump is the next action then it will be performed.




WALL SLIDING
- characters which can grip walls and slide down them have a wall_slide_friction (slows down 'falling' while attached to the wall) and wall_slide_terminal_velocity which is the max speed the character can be sliding down a wall
- characters can grab walls by pressing the grab button. this also opens doors, flicks levers, etc. this may just be the action button, but we don't know yet.
- wall sliding occurs when the player is not holding the grab button
- pressing the jump button will jump slightly away from the wall and stop the slide
- if the player is holding the grab button and pushing toward the wall, they're climbing up
- if the player is holding the grab button and pushing away from the wall, they're climbing down







MULTI-JUMPING
- I'm probably going to fudge it so that technically you have a platform each time you jump, but if I don't
- var currentJump, var maxJumps. current jump starts at maxJumps and counts down until it's zero. each jump decrements. maxJumps is just a defined number. currentJump is set to maxJumps upon hitting the ground