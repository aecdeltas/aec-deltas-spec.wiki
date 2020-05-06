3D Repo developed a .bim file format C# library. This file format is loosely based on the original SRC implementation which eventually transformed into glTF. Underneath, it is effectively just a JSON header which lists the offsets for individual components which is followed by a binary dump of the payload (i.e. meshes, transofrmations, colours, materials, metadata, etc). More information can be found here: https://github.com/BHoM/3DRepo_Toolkit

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
