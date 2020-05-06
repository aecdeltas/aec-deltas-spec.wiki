

3D Repo developed a `.bim` (.BIM) file format, and a related C# library that allows to import and export from this format. 

The .BIM file format is loosely based on the original SRC implementation, which eventually transformed into [glTF](https://www.khronos.org/gltf/). Underneath, it is effectively composed by: 
- a JSON header, which lists the offsets (integer pointers) for the individual components defined below
- a binary dump of the payload, which is made of meshes, transformations, colours, materials and metadata. 

More information can be found here: https://github.com/BHoM/3DRepo_Toolkit

![image](https://user-images.githubusercontent.com/3008807/81178196-c1aaf500-8f9f-11ea-9287-8700b7cc1103.png)


### .BIM C# stand-alone library
* Generates 3D Repo specific file format (based on SRC which is pre-cursor to glTF)
* Allocates JSON header with offsets binary payload
* Includes meshes, colours, materials and metadata

### Future work:
* Add support for textures
* Optimise performance further
* Add to plug-ins for Revit, etc.

![image](https://user-images.githubusercontent.com/3008807/81178243-d38c9800-8f9f-11ea-90d7-2a514d313468.png)

Structural model with metadata loaded from BHoM into 3D Repo.
