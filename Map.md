The Map class handles turning a file into the internal representation of the geography. Also responsible for the code that updates and recalculates where water is.

# Ivars

* width — how wide the map is.
* height — how tall the map is.
* wet — list of which nodes have water in them (ie a depth > 0).
    * Can be unordered.
    * Needs to be iterable.

# Methods

*     Map(String fname)
    * Takes filepath and turns into 2D array of Nodes.
    * Sets Node elevation ivar based on z attribute of data point.
*     public void calculateMap()
    * Calculates all water moves across the entire Map.
    * Runs pickOption() on each node in wet.
    * After recalculating everything, calls Display.redraw() to redraw the visual representation.
*     public Node pickOption(Node n)
    * Runs getOptions(Node n) and picks one of the options for the water to move to.
    * Returns that picked option.
        * To begin with it can pick randomly, we can make this more sophisticated later.
*     public Bag<Nodes> getOptions(Node n)
    * Looks to see which of the other Nodes surrounding n could be destinations for Node n's water (ie which of the surrounding Nodes are of equal or lower level.
    * Returns an unordered list/bag/etc of those Nodes.
*     public void flow(Node from, Node to)
    * Based on the difference of Node.level between the from and to nodes, it calculates how much water should be moved from one Node to the other, then adjusts those nodes' depth attributes appropriately.
    * If a previously unwet node is now wet, add it to Map.wet.
