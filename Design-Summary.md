# Design Summary

The project follows the standard android project layout. We use three activities to build the game:

* Welcome Activity (Welcome page, user can choose to play or view scoreboard)
* Main Activity (Game, user play game in this activity)
* Rank Activity (Scoreboard, user can see score records)

Main activity encapsulates a custom View (`GameView`) which is responsible for interaction (handling touch events) and drawing the game scene.

---

We follow the Object Oriented Programming convention.

Everything that will be painted on screen is subclass of `Sprite` (A name conveniently borrowed from Eric's lecture). Sprite encapsulates screen coordinates, bitmap texture and a flag indicating whether the sprite is destroyed (be removed from screen).

There are five types of things: PlayerPlane, EnemyPlane, Explosion, Bullet, and Bonus. They are distinct subclasses because their state transition across game ticks are different (heterogeneous), which are explained below:

|           | Movement       | Movement Direction |   Interactions    | Destruction Cause |
|--------------|----------------|-----------------|-------------------|------------------|
| PlayerPlane  | Player input   | N/A             | Bullet, EnemyPlane      | HP         |
| EnemyPlane   | Self regulated | Fixed / Vary    | Bullet, PlayerPlane     | HP, Time   |
| Explosion    | Follow destroyed object | Fixed  | No collision            | Time       |
| Bullet       | Self regulated | Fixed           | PlayerPlane / EnemyPlane| HP, Time   |
| Bonus        | Self regulated | Vary            | PlayerPlane             | Time       |


Game logics are kept in GameView. We decide not to put actions that change states of other objects in subclasses. The reasons of using this design are:

* Give us a clear big picture of game rules, so we can conduct code reviews to determine if our code aligns with game design in our mind.
* Allow easy extension of game rules, allow for complex interaction between objects (May be in the future, enemy planes will try to destroy bonuses)
* Avoid allocating responsibilities to objects without insufficient to fulfill the responsibility (PlayerPlane do not know where the enemy bullets are).
* Avoid issues with commutative action. (PlayerPlane collide with EnemyPlane is the same as the latter colliding with the former. In this case, write collision detection method in either class is inappropriate. If both class has collision detection method, it's duplication.)

Objects, such as BossPlane and Bonus, has segmented moving path. This is achieved by overriding Sprite's default state update method, and maintaining states that identifies path segment and game ticks elapsed during current segment. Such objects change path segment identifier when current ticks reaches the value defined in path.

---

Scoreboard persistence is implemented using java's Serializable. Because we are not planning to share data with other Apps. The storage is application-private (as defined by android). So there is no need to implement a portable format.

---

A separate timer (updateInterval) is used to trigger game state update, so game progresses at the same pace, regardless of user's mobile phone performance. Though we do change collision detection to happen after each repaint (See [implementation note](https://github.com/realmadrid/aircraft-battle/wiki/Implementation-Note)).