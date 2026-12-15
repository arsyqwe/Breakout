# Breakout (Unity)

A Breakout game in Unity 6 where the ball does **not** use Unity's physics engine.
Collision is done by hand, so the ball never tunnels through bricks even at very low frame rates.

## How the collision works

Every frame the ball's movement is treated as a line segment from its current to its next position.
Each brick's rectangle is expanded by half the ball's size (so the ball can be treated as a point),
and the segment is intersected with the edges that face the ball's direction.
Of all hits, the closest one wins, the matching velocity component is reflected and only that brick is destroyed.

Because the test is on the whole path rather than the end position, a fast ball or a frame drop
cannot skip over a brick. This was tested by forcing the game down to 3 FPS (the debug keys are still in `Wall.cs`, commented out).

## Feel

- Squash and stretch on the ball when it moves and when it hits
- Spring-damped tilt of the paddle depending on where the ball lands
- Particle effects coloured by the brick that was hit, warning effect when the paddle misses

## Team

- **Ismail Cetintaşli** ([@arsyqwe](https://github.com/arsyqwe)): ball movement and collision, paddle, game logic
- **Sezer Ataş**: models, particle effects, brick colours

## Running

Unity **6000.3.10f1**, open the project and play the main scene. Controls: `A` / `D`.
