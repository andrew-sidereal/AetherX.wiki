# Implemented

**Preliminary Per-Body Broadphase AABB Prior to Fixture AABB Test**
* Greatly reduces collision detection time for bodies containing more than one fixture.
* PR: https://github.com/alundgren04/AetherX/pull/4

# Proposed



Record for each proxy... Each aabb... The "tick" it collided at... In debug, if tick is less then X ticks ago then renders AABB box diff color. 
Tried... didn't work well. May want to store global hashlist for fixture proxy Id, body proxy Id... Render grey if not found, otherwise color ... Eh... Worth it? Kind kind of see when they recalculated.


...

Only recalc fixture proxies if body aabb is colliding... 

Synchronize() seems to do the aabb recreation... A good place to measure the radius of body, if needed 

Any time AABB is recalculated, record tick time. In debug view, highlight if it happened recently. Goal:  low # highlights.

Optimization: only test collisions for bodies which have this body aabb collided or have had their body aabb moved.... I.e. had their body aabb recalced... Otherwise, no need!

Circle aabb calculating incorrectly by rotation... Maybe they have non-zero vel?

If only one fixture, no need to do fixture test. Body is enough. Body aabb should match fixture aabbs in this case.

Don't fatten body aabb beyond fixture aabbs.. currently they don't quite match. 

Compare Aether testbed to broadphase.... Once running 100% match, then merge into AetherX master. Incorporate Aether updates after...

Make sequence diagram of aether? Hmm... Overkill?





