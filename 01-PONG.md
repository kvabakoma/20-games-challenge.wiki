# Godot Pong Notes

Notes from a chat about the first game in the 20 Games Challenge, built in Godot.

## Current setup

- Main scene acts as the container and owner of game logic.
- Separate scenes for the wall, the paddle, and the ball.
- Top and bottom walls are static bodies, hard-coded in size and position for this first game.
- No scripting yet.
- The main scene's script holds the game state and game flow, and also keeps the score.
- Main instantiates the top and bottom walls, two goal Area2Ds, two paddles, the ball, and the UI.
- UI is not designed yet. A CanvasLayer with Control nodes keeps it fixed on screen regardless of the game world.

## Ball: character body from the start

- Decision: the ball is a CharacterBody2D from the first version. The earlier plan to try a RigidBody2D first and rewrite later is cancelled.
- Reason it matters: with a character body the ball's script controls the bounce, so the angle can depend on where the ball hits the paddle. Offset from the paddle's center is turned into an angle, steeper near the edges and flatter in the middle.
- A rigid body with bounce 1, friction 0, gravity scale 0 and linear damping 0 would only mirror the angle, so rallies become predictable. Linear damping is like air resistance, a constant drag that slows the body.
- The word for the bounce is ricochet, or just bounce or reflection.
- Ball scene: a sprite plus a CharacterBody2D in floating mode.
- Speed is a single number, such as 400 pixels per second. Velocity is speed plus direction together, a vector with x and y parts. Keep speed as a tunable number and build velocity from a direction times the speed.
- Start method: the main scene decides which side is served and passes the direction, minus one for left and plus one for right. The ball picks a random angle inside a cone and builds its velocity. Limit the cone to roughly 30 degrees either side of horizontal, so the ball is never nearly vertical or dead flat.
- Physics process: every tick, call move-and-collide and check the result. If it hit a wall or anything that is not a paddle, bounce the velocity off the collision normal.
- If it hit a paddle: take the ball's Y minus the paddle's Y, divide by half the paddle height, giving minus one at the top edge, zero in the middle, plus one at the bottom edge. Map that onto an angle within a cone.
- No separate direction variable is needed, because velocity is the direction. Build a unit direction from the new angle, multiply by speed, and assign it to velocity. Speed stays constant because only the direction changes.
- Reset function: puts the ball back at the center and stops it, ready for the next serve.
- Enabled switch: like the paddles, so main can freeze the ball during goal scored, paused and game over.
- Optional: increase the speed slightly on each paddle hit to keep rallies from dragging.

## CharacterBody2D basics

- A body you drive yourself: you set velocity in code and the engine handles collisions.
- Do movement in the physics process function, not the regular process.
- Platformers: add gravity, read input, use move-and-slide, and use is-on-floor to gate jumping.
- Top-down games: no gravity, set velocity from input direction.
- For Pong, set the motion mode to floating, which is the top-down mode, for both paddles and ball.

## move-and-collide vs move-and-slide

- move-and-collide moves by a vector, stops at the first hit, and returns a collision object with the normal and what was hit. It never bounces on its own. You react by bouncing the velocity off the normal. Best for the ball.
- move-and-slide uses the body's velocity property and slides along surfaces instead of stopping. Best for the paddles.
- Neither is a callback. move-and-collide returns a result you check right after the call. For callback-style detection, use Area2D signals.

## Paddles

- CharacterBody2D, moved up and down with move-and-slide in floating mode.
- No clamping needed, because the static top and bottom walls physically stop them. Make sure collision layers and masks include the walls.
- If clamping manually instead: minimum is the top wall's bottom edge plus half the paddle height, maximum is the bottom wall's top edge minus half the paddle height.
- One paddle scene and script serve both players. No graphics work for now, only functionality.
- Script pieces: a controls enabled boolean with a setter, a direction number (minus one is up, zero is still, plus one is down), an exported speed, and exported names for its up and down actions.
- In the physics process function, if controls are disabled, do nothing. Otherwise set velocity to direction times speed and call move-and-slide. Use the physics process, not the regular process, so wall collisions behave consistently.
- Keys are defined as actions in Project Settings, Input Map: player one up and down, player two up and down. The axis between the down and up actions gives the direction number directly.
- Game modes: two players on one keyboard, or one player against an AI.
- AI decision: the AI presses the player two actions itself, so the paddle has a single input path and treats human and AI the same. It compares the ball's Y position to the paddle's and presses up or down.
- Catch: in AI mode the player two keys must be ignored, and the AI must release its actions when it stops, or the paddle looks stuck.
- AI tip for later: perfect tracking is unbeatable, so give it a slightly lower speed than the ball or a small reaction delay.
- The AI script can wait until the human version works.
- Reset function: the paddle stores its starting position when it loads. Reset puts it back there and zeroes its velocity. Main calls it together with the ball's reset when the next round starts, so every round begins fair.

## Who decides the bounce

- The ball's script decides, since the ball calls move-and-collide and gets the collision info.
- If it hits a wall, bounce the velocity off the normal. If it hits a paddle, compute the angle from the hit position relative to the paddle's center.
- Put the paddles in a group so the ball can check what it hit. The paddle just moves and exposes what the ball needs, like its height.

## Walls and screen size

- Walls are StaticBody2D nodes, since they never move. Each needs a collision shape, and a rectangle is enough.
- Decision: walls stay hard-coded in size and position. Making the play field responsive to different screen ratios is skipped for this game.
- A cheap alternative to responsive code, to look at later: in Project Settings, set a fixed base resolution for the game window and pick a stretch mode, so the whole game scales to fit the window. These are settings, not code.

## Goals

- An Area2D behind each paddle with a collision shape.
- The area's built-in body entered signal is handled inside the goal area's own script, which then emits a custom signal, goal scored, carrying the area's player ID.
- Make sure the ball's collision layer is one the areas detect. Areas only detect, they never block.
- Put the ball on its own collision layer and set each area's mask to that layer, so only the ball can trigger it and no extra checks are needed. A group called ball with a check in the handler is the alternative.
- Each goal area has an exported player ID. Both areas connect to one handler function in the main scene, which awards the point and resets the round.
- Open decision: pick whether the ID means who scored or who got scored on, and stick to it.

## Game state

- An enum in the main script with menu, playing, game over, and optionally paused.
- Use a match statement, and route all state changes through one function. That function is the single place to show or hide UI, reset scores, and start or stop the ball.
- Paused freezes the ball and paddles and shows a small overlay until the player resumes.
- Planned states: start (runs once before the game), play, paused, game over.
- A fifth state, goal scored, freezes the ball and paddles, blinks a large GOAL text with the score, and runs a timer. When the timer ends, the game returns to play, or goes to game over if someone has three goals.
- The first player to reach three goals wins. Keep that number as a constant so it is easy to tweak.
- A change-state function takes the new state, stores it, and uses a match statement as a thin dispatcher. Each branch is a one-line call to a helper function named enter game state X, for example enter game state play or enter game state goal scored.
- Per-frame behaviour is separate: the process functions can also match on the current state, for example only reading paddle input while in play.
- Each enter function does the one-time setup for its state: show the menu, reset scores, freeze the ball, start the goal timer. Names use snake case, per Godot style.
- One function per state is enough for a game this size, with no separate update function. Per-frame logic mostly lives in the ball and paddle scripts. Split further only if a state gets messy.

## Enabling and disabling controls

- The change-state function tells each paddle whether controls are on, through a setter on a boolean such as controls enabled.
- In the paddle's physics process, it reads input and moves only when that boolean is true.
- Chosen over checking the game state every frame inside the paddle, because that would couple the paddle to the main scene. Passing the flag down keeps the dependency one way, from main to paddle.
- The setter can be a proper property with code that runs on assignment, for example zeroing the velocity when controls are disabled so a frozen paddle does not keep gliding. A plain function works just as well.
- Alternative for the paused state: Godot can pause the whole scene tree, and individual nodes can be set to ignore the pause.