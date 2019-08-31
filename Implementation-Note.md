1. Hardware acceleration is turned **off** for Main Activity. This improves performance consistency on certain phones with incompetent GPUs.

2. Bitmaps are loaded all at once and stored in memory when Main Activity starts. This makes sure when boss spawns (is first drawn), the game will not spend time loading bitmaps, thus causing a small lag.

3. Collision detection is implemented as Alpha(Transparency) check after Rectangle region overlap. Because our plane model is usually a triangle shape. Detecting rectangle overlap is insufficient. In fact, planes are marked as collided even their texture (wings) are still away from each other with some pixels in vertical direction. This might cause confusion to users trying to dodge bullets.

4. Collision detection is performed after each repaint. This ensures collision only happens when two sprites really overlap on screen. If we perform collision detection in internal game state update, player may see planes being destroyed due to collision when they have not appeared collided due to difference in timing. (Game states updates at 60fps, but repaint is limited 30fps because of poor phone performance)

5. Focus loss is detected. And game will pause if App window lose focus. This is to allow users to pause the game should anything urgent arises.