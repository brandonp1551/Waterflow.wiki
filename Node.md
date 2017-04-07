Each (x, y) coordinate of the Map is a node. Nodes store the data for surface elevation and water depth.

# Ivars

* elevation - how tall the surface is (ie, the height read in from the source file).
* depth - how much water is at a particular node (ie, the height of just the water)

# Methods

*     Node(Double elevation)
    * Initializes Node with elevation from parameter.
    * Verifies Node is valid.
*     public Double getElevation()
    * Returns the elevation ivar of the Node.
*     public Double getDepth()
    * Reurns the depth ivar of the Node.
*     public getLevel()
    * Returns the sum of the depth and elevation ivars.
