# Data formats #

ShapeSpace explorer currently requires two files in order to load and explore a population of shapes in shape space.

  * A mesh file describing connectivity between the nodes of the 3D objects.
  * A population file listing the positions of nodes for all shapes in the population.

# Mesh file #

Shapes in the model are defined by the positions of a number of points in 3D space. We assume connectivity between these points remains constant across the population. The mesh file defines this connectivity. As an optimization, the positions of the nodes in this file are assumed to correspond to the mean shape of the population.

For the current version of ShapeSpace explorer, the mesh file should be in the VTK XML PolyData (`*.vtp`) format. This format can be created from any VTK application using the vtkXMLPolyDataWriter.

# Population file #

The population file is a simple tab-separated text file, listing the shape vectors that describe the individuals in the population. Each line of the file is a shape vector and each value is interpreted as a floating point value. The shape vector consists of the _x,y,z_ positions for each of the nodes in the mesh. The number of values on each line of the population file should therefore be equal to three times the number of nodes in the mesh file.