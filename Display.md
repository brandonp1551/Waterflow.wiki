The Display class is responsible for creating and updating the visual representation of the Map.

# Methods

*     Display(Map m)
    * Takes in the Map as a parameter, and creates a visual representation of it.
    * The lower in elevation a Node is, the darker it should be colored.
*     public void redraw()
    * Reads in new data from the Map and updates the display based on the new depth values.
    * The greater the depth of a Node is, the darker it should be colored.
*     public Node colorValue(Double value, Double min, Double max)
    * Just like the greenValue() code we wrote as an assignment.
    * Could possibly make the min and max value for elevation and depth ivars of Map.