# DRAFT.#
## PSEUDO CODE -- CREATED IN TANDEM WITH CODING FOR PLANNING PURPOSES.

Similar to how a body may "sleep" to reduce computation, if a body is outside of any "active areas" then it may be "hibernated." That is, completely removed from the "active" world and stored until needed in a "hibernated" world which doesn't update and is used just for storage and world querying. 

var world = new World(); // this is your typical world. update it and use it normally.
world.EnableHibernation = true; // turn on hibernation.

When hibernation is enabled, it instantiates a HibernationManager, accessible via World.HibernationManager.

Internally, HibernationManager instantiates its own world object to store hibernated bodies. 
IDEA: What if that world also had hibernation enabled? Multiple levels of hibernation? Interesting. Need to think about it more.

HibernationManager has a collection of "ActiveAreas," which are positions and radii. They can be locked to a given body to track the body's movement. They also contain a collection of references to all bodies within them.

HibernationManager has "Update" called on it each frame. It..
  moves each "ActiveArea" to match its associated body's position, if it has one.
  
When an

Each update, HC
AABBs representing all 

 