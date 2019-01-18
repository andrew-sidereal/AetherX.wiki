# DRAFT.
## PSEUDO CODE -- CREATED IN TANDEM WITH CODING FOR PLANNING PURPOSES.

Similar to how a body may "sleep" to reduce computation, if a body is outside of any "active areas" then it may be "hibernated." That is, completely removed from the "active" world and stored until needed in a "hibernated" world which doesn't update and is used just for storage and world querying. 

`var world = new World(); // this is your typical world. update it and use it normally.`
`world.HibernationEnabled = true; // turn on hibernation.`

When hibernation is enabled, it instantiates a HibernationManager, accessible via World.HibernationManager.

Internally, HibernationManager instantiates its own world object to store hibernated bodies. 
IDEA: What if that world also had hibernation enabled? Multiple levels of hibernation? Interesting. Need to think about it more. I really like the idea of doing this multiple layers down. Each layer should "fatten" the active area. This will allow each "hibernated" world to stay lean without a TON of bodies. The amount of "fattening" of AA could be automatically adjusted to attempt to balance the number of bodies between all hibernated worlds. Decrease the amount of "fattening" to push more bodies deeper into hibernation. Add more hibernated worlds as needed. Multithreading could be a big win here. 

HibernationManager has a collection of "ActiveAreas" ("AA"), which are positions and radii. They can be locked to a given body to track the body's movement. They also contain a collection of references to all bodies within them.
  
ActiveAreas may be instantiated to track a given body or be locked to a specific position (which may then be updated independently and suits itself to 'view' center).

When an ActiveArea is instantiated, it queries the world to determine all objects which are totally within it and all those which are partially within it. It stores collections of all these bodies and an enum value for whether they're totally or partially within the AA.

AA have a boolean ExpirationEnabled property.
TRUE = if no collisions occur within the AA (for any bodies within it), then the AA is removed.
FALSE = AA never expires. it must be manually removed.

HibernationManager has "Update" called on it each frame. It..

  0. flushes all bodies from unhibernate list into active game world, clears list.
  1. moves each "ActiveArea" to match its associated body's position, if it has one.

Within "active" world...

  2. loops through all bodies in or partially within the AA and updates their enum status. It could also be updated to "outside" if the body has left.
  this is done by creating an AABB via the position and radius and querying the world. http://www.iforce2d.net/b2dtut/world-querying
  event fires for each body when its enum status changes...
     * if changing to "totally within" then if that body has an AA area with ExpirationEnabled, then that AA area is removed. 
     * if changing to "partially within" or "outside" and that body has a non-zero linear velocity and/or a non-zero angular velocity, then it has its own expiring AA created to track it, if it doesn't already have one. (when AAs are created, the first thing they do is populate with all bodies within them.)

Once all AA have been updated, loop over all AA again, and for each body "outside" of the AA, search all other AAs to see if they have the body in any state other than "outside." if not, hibernate the body. either way, remove the body from the list.
 
Next... we see if any bodies need to be unhibernated...

each AA... queries for any bodies which collide with its AABB... then does radius check to see if body's radius is within it at all. if it is, then body is removed from hibernation world and added to a "unhibernate" list. 
NOTE: this should be done on its own thread...?

each body will have to store its "lastCollisionTickTime" in order to determine how long it has been since collision. hook some global event with hibernation manager.

when a body-tracking AA expires...
   one AA update loop executes, which will override collision checking to simply set all bodies as "totallyoutside"...
   this will do the usual logic of checking to see if they're in another AA, otherwise hibernating.
after all AA updating, remove all expired AAs. they should have no bodies within them at this point, due to the above.

TestBed:
highlight bodies which have recently collided, get dimmer when it has been a long time.
two worlds rendered -- like the multithreaded world example (https://i.imgur.com/AvnV4g6.png). ability to see things going to and from the active world. render AA as well. color objects based on whether they're partial, in, or out. 

TODO:  
OwnActiveAreaExpireBehavior = Destroy, Hibernate

IDEA:
add to an AA's expiration time whenever it has a body added... seems sensible. 

FUTURE OPTIMIZATIONS:
* body unique int identifiers which may be looked up by dictionary look-up, rather than loop searches. perhaps create an extension of List which automatically creates this dictionary/hash look-up table and maintains it... then just replace each body list with this... can then use for fixtures and such too... just need them to inherit an IUniquelyIdentified interface which provides the Id. 
* now that all bodies are within an active area, and we can easily find those AA which overlap, we can use this to reduce the number of bodies to evaluate for collision detection. for each body, only compare body AABB collisions with those bodies in the same AA or AA which touch this AA. This should be VERY fast. the cost is organizing bodies into the AA, and we're already paying for that with hibernation logic itself.
* divide AA into groups and only execute unwaking hibernated bodies once every X frames. this will reduce the overhead of searching entire game world for AA collisions.
* add a deeper hibernation... which moves any hibernated bodies which aren't near to an AA to disk instead of memory. just store their AABB in memory.

LIMITATIONS/FUTURE ENHANCEMENTS:
- Doesn't support joints, controllers, etc., only bodies. I think joints is the most important to add. Perhaps extend each body-tracking active area to instead be able to track a collection of bodies joined by joints. my game won't use joints for now, so not a priority for me at the moment. My game will use controllers, but they'll have huge effect areas and I don't want to use hibernation on them, otherwise they'll wake far too many objects. 

IDEAS:
- Ability to mark objects (controllers, bodies) HibernationBehavior to...
*  DestroyOnHibernate -- e.g. missiles, bullets
*  NeverHibernateWakeNearby -- e.g. bodies with joints... meh.
*  NeverHibernateDoNotWakeNearby -- e.g. large controller areas.
*  Hibernate -- e.g. default bodies. this is typical behavior.
- Ability to work with joints... when checking if a bodyAA is expired, check if it has a body joined to it with a joint. if it does, only remove that bodyAA if the other one is ready too... must remove all jointed bodyAAs at the same time... at which time the joints also get hibernated. Other way too -- if unhibernating, must also unhibernate all associated joints and their bodies... recursive...


TODO: 
- enable smooth toggle/untoggle of hibernation. 
- move hibernation toggle to base Test.cs
- enable hibernated body rendering by default
- optimize rendering to only render what is currently in the view region.
- enable hibernation for all tests by:
* move the hibernate-specific debug view to debug view itself. hibernation rendering should be a flag.
* add "h" hotkey to toggle to base test
- then, test all other tests to see how it works.
-

BUGS:
- joints don't survive hibernation
- if bodies are within eachother's AA, they won't hibernate... they must leave eachother's AA entirely. if they all are expired, then they all hibernate.. or if no collision for Xsec then hibernate. TBD.
- conveyer doesn't work... probably due to events not surviving hibernation. 
     - fix1: could use IDs instead of ref checks.
     - fix2: don't deep clone, just remove and add same object.

TODO: 
- move isExpired to baseAA. bodytracking uses timer, independentAA uses manual set.