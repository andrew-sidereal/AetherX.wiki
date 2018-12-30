# DRAFT.#
## PSEUDO CODE -- CREATED IN TANDEM WITH CODING FOR PLANNING PURPOSES.

Similar to how a body may "sleep" to reduce computation, if a body is outside of any "active areas" then it may be "hibernated." That is, completely removed from the "active" world and stored until needed in a "hibernated" world which doesn't update and is used just for storage and world querying. 

var world = new World(); // this is your typical world. update it and use it normally.
world.AddController( hibernationController ); // add the hibernation controller which will do all the magic.

HibernationController ("HC") has a collection of positions and radii for each "active area."

Each update, HC
AABBs representing all 

 