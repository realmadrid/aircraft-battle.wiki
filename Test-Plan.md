Instrumentation is necessary because certain features relies on android (bmp, graphics)

---

Automatable tests (including instrumented tests):

Certain tests are conducted across components (such as collision, they act as some degree of integration test).

In our design, most of game logic is performed in GameView / GameLogic, individual class do not pack much features. Testing getter/setters (which simply pass things to underlying attributes) alone is not meaningful.

* Sprite
  * [x] getter / setter
  * [x] collision detection
  * [x] move (by offset), moveTo
  * [x] getCenter{X, Y}
* Bullet
  * [x] fly vertically across screen
  * [x] marked as `destroyed` when off screen
  * [x] marked as `destroyed` when hit enemy planes (test in GameView, collision deps on GameView)
* Player Plane
  * [x] eventually move to last touched position (test in GameView)
  * [x] move only when user's finger touches screen (test in GameView)
  * [x] player hp reduced when hit by plane
  * [x] player hp reduced when hit by bullet (tested in Boss's high level feature test)
* Enemy plane
  * [x] hp reduced on bullet collision
  * [x] destroyed if hp == 0
* Boss 
  * [x] spawns at top, then move vertically into position, then move horizontally
  * [x] shoot bullets at player (test in GameView)
  * [x] spawns when player reached certain score (test in GameView, together with previous one)
* Explosion
  * [x] won't collide
* Bonus
  * [x] hp bonus add player hp
  * [x] bullet bonus increase player bullet number
* GameView (Game Logic)
  * [x] initial position at center, somewhere near bottom
  * [x] game state update
  * [x] player sends bullet
  * [x] score increases as time passes
  * [x] destroyed enemy planes adds corresponding scores
  * [x] destroyed sprites are removed
  * [x] game stops when player plane is destroyed
* Scoreboard
  * [x] remove lower scores
  * [x] sorted in descending order
* Interval Scheduler
  * [x] schedule at desired interval
  * [x] start and stops

Manual tests / validation:
* [x] plane touch move is smooth
* [x] game ticks at reasonable speed and difficulty
* [x] collision modeling makes sense (plane is not a strict rectangle)
* [x] score screen is really painted when player is destroyed
* [x] score is stored to scoreboard (because scoreboard file IO has side effect, can not guarantee correctness)
* [x] scoreboard persists across App shutdown
* [x] explosion play animation, then destroys (computer don't know what's animation)
* [x] performance is acceptable (do not lag)
* [x] bonus moves in some interesting way (uncommon movement path)


#### Note

GameView test serves as some kind of integration test, which ensures all components work with each other.

Manual test is required because everything is painted on canvas, and there is no trivial way to programmatically and reliably understand what's being painted (unless using alien AI technology).
