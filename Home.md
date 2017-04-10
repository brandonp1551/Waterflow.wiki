Welcome to the Waterflow wiki!

# UMR and Code Structure

* [[Map]] — handles turning a file into the internal representation of the geography. Also responsible for the code that updates and recalculates where water is.
* [[Node]] — each (x, y) coordinate of the Map is a node. Nodes store the data for surface elevation and water depth.
* [[Display]] responsible for creating and updating the visual representation of the Map.

XYZ data generator - http://topex.ucsd.edu/cgi-bin/get_data.cgi