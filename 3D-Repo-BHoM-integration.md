The BHoM-3DRepo integration leverages the Adapters and the BHoM conversions to import data from certain softwares and then export that to 3DRepo.

The BHoM allows connection through a multitude of different softwares, like Revit or Autodesk Robot. In the examples below, we illustrate the following two cases:
1. A model is imported from Revit, converted to BHoM object model, and then exported to 3DRepo
2. A model is imported from Robot, converted to BHoM object model, and then exported to 3DRepo

The process always passes through a central step of conversion of the model to BHoM schema. This allows to maintain the same features available through all the software supported by BHoM, and leveraging the library of BHoM functions.


### 1. Extract a model from Revit and upload that to 3DRepo through BHoM

![image](https://user-images.githubusercontent.com/6352844/81199975-43f4e280-8fbb-11ea-9a14-925d047fc879.png)

#### Peform the diffing of the model between different revisions:

![image](https://user-images.githubusercontent.com/6352844/81199316-6b977b00-8fba-11ea-93c0-102bf10f25d1.png)

### 2. Structural model
Structural model with metadata loaded from BHoM into 3D Repo:
![image](https://user-images.githubusercontent.com/3008807/81178243-d38c9800-8f9f-11ea-90d7-2a514d313468.png)



## .BIM File format
3D Repo developed a `.bim` (.BIM) file format, and a related C# library that allows to import and export from this format. 

The .BIM file format is loosely based on the original SRC implementation, which eventually transformed into [glTF](https://www.khronos.org/gltf/). Underneath, it is effectively composed by: 
- a JSON header, which lists the offsets (integer pointers) for the individual geometry components listed below plus all the other text-based data entries such as colours/materials, metadata, transformations (as array of doubles), etc.
- a binary dump of the payload, which is made of meshes.

More information can be found here: https://github.com/BHoM/3DRepo_Toolkit

![image](https://user-images.githubusercontent.com/3008807/81178196-c1aaf500-8f9f-11ea-9287-8700b7cc1103.png)


### .BIM C# stand-alone library
* Generates 3D Repo specific file format (based on SRC which is pre-cursor to glTF)
* Allocates JSON header with offsets binary payload
* Includes meshes, colours, materials and metadata

### Future work:
* Add support for textures
* Optimise performance further
* Add to plug-ins for Revit, etc
