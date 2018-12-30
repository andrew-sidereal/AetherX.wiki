# DRAFT.
## PSEUDO CODE -- CREATED IN TANDEM WITH CODING FOR PLANNING PURPOSES.

Similar to how a body may "sleep" to reduce computation, if a body is outside of any "active areas" then it may be "hibernated." That is, completely removed from the "active" world and stored until needed in a "hibernated" world which doesn't update and is used just for storage and world querying. 

var world = new World(); // this is your typical world. update it and use it normally.
world.EnableHibernation = true; // turn on hibernation.

When hibernation is enabled, it instantiates a HibernationManager, accessible via World.HibernationManager.

Internally, HibernationManager instantiates its own world object to store hibernated bodies. 
IDEA: What if that world also had hibernation enabled? Multiple levels of hibernation? Interesting. Need to think about it more.

HibernationManager has a collection of "ActiveAreas" ("AA"), which are positions and radii. They can be locked to a given body to track the body's movement. They also contain a collection of references to all bodies within them.
  
ActiveAreas may be instantiated to track a given body or be locked to a specific position (which may then be updated independently and suits itself to 'view' center).

When an ActiveArea is instantiated, it queries the world to determine all objects which are totally within it and all those which are partially within it. It stores collections of all these bodies and an enum value for whether they're totally or partially within the AA.

AA areas have an ExpirationMode which may be set to "SlidingExpiration" or "NoExpiration."
SlidingExpiration = if no collisions occur within the AA (for any bodies within it), then the AA is removed.
NoExpiration = AA never expires. it must be manually removed.

HibernationManager has "Update" called on it each frame. It..
  moves each "ActiveArea" to match its associated body's position, if it has one.
  loops through all bodies in or partially within the AA and updates their enum status. It could also be updated to "outside" if the body has left.
  event fires for each body when its enum status changes...
     if changing to "totally within" then if that body has an AA area, then that AA area is removed.
Each update, HC
AABBs representing all 

 