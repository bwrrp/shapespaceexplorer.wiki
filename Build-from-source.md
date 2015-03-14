# Prerequisites #

ShapeSpace explorer was developed on Windows, but uses only cross-platform libraries and tools. It should therefore run on Windows, Linux and Mac. Because ShapeSpace explorer uses some advanced GPU functionality (render-to-texture, shaders, occlusion queries) a relatively recent graphics card is required to run the software.

ShapeSpace explorer makes use of a number of software libraries, which will need to be installed and/or compiled before the application can be built. Please refer to the documentation provided with these libraries for details on how to do this.

  * [VTK](http://www.vtk.org/)
  * [Qt](http://qt.nokia.com/)
  * [NQVTK](http://github.com/bwrrp/nqvtk) and the [NQVTK-gui-qt](http://github.com/bwrrp/nqvtk-qt) support library.
  * [IT++](http://itpp.sourceforge.net/)

# Getting the source #

We use the Git source control system for the ShapeSpace explorer source code. This means you can easily get a local copy of not only the current source code, but also the complete history of the project.

# Configuration #

Like VTK and NQVTK, ShapeSpace explorer uses [CMake](http://www.cmake.org/) in order to generate project and/or makefiles for compiling the project with your preferred toolset. First download and install CMake, then point its source path at the directory where you checked out the source code. It is best to create an empty directory for the build path, which is where the generated project files and binaries will be placed.

After clicking Configure, CMake will likely prompt for the locations of some or all of the required libraries. The following table details some of the locations that should be provided.

| **CMake variable**    | **Set this to** |
|:----------------------|:----------------|
| ACML\_lib            | Path and filename of the AMD Core Math library (used by IT++)                         |
| ITpp\_PATH           | Path to the IT++ headers (containing the itpp directory) |
| ITPP\_debug/release  | Paths and filenames of the IT++ libraries for debug and release builds, respectively |
| NQVTK\_DIR           | The CMake build path for NQVTK |
| NQVTKGui\_DIR        | The CMake build path for NQVTK-gui-qt |
| QT\_QMAKE\_EXECUTABLE | Full path and filename of the Qt qmake executable |
| VTK\_DIR             | Either the CMake build path or the installation path for VTK |

# Compiling #

After the Generate option is available in CMake, select it to generate project files for your preferred toolset (e.g., a Visual Studio project, GNU makefile, ...) in the build directory specified earlier. Finally, simply use these files to compile the application.