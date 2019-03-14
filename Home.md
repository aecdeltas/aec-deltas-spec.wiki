# User Requirements
## 3D Repo
Technical requirements:
* Files to be decomposed into object level components;
* Individual changes (deltas) to be streamed one at a time;
* File-format independent delta definition that can support IFC but also any other data representation;
* Two end-points to be able to synchronise over time to the latest state;
* End-to-end data encryption including at rest;
* Scalability to large infrastructure projects;
* Ability to exchange either object definitions or triangulated meshes where required.

## Rhomberg
Defining scope of project:
* Horizontal asset delivery (design & construction phase) as per RSRG work in Rail: traditional or Slabtrack - design information
* Focus on new build, with lesser priorities on the "Operate phase"; De- prioritise Re-furbish; these will be dealt in the Project evaluation
* Must include pre-construction and construction workflows, including the simulation of construction
processed:

Process and data needs will be detailed as part of the WP2 in M2 and M3:
* Designing to tender level & planning approval (Grip stage 3 to 4)
* Designing to construction level  & construction approval (Grip Stage 4 to 5)
* Enabling grip 5 information into Grip 3 stage - design for fabrication / early contractor involvement
* Quantifying of material quantities, temporary works, and labour content during GRIP stages 2 to 6 by enabling data exchange between design tools and estimation tools (Bentley and Autodesk to CostX, Tylos and Rib)
* Planning of timescales, site access, material flows during GRIP stage 4, 5, 6 by enabling information exchange between desing tools and planning tools (Bentley and Autodesk to Synchro and Tylos)
* Linking of tool outputs to dashboarding and visualisation tools to present / optioneer outcomes at global KPI level

See https://www.transwilts.org/images/pdf/Guide_to_Rail_Investment_Process-1.pdf for GRIP stages definition

## HOK
* The format to support versioning or not?
* Random access, read parts of the dataset (jump to a specific location or just the latest updates)
* A file (local) representation and a server-side representation
* USD file with a random access, is it useful? Works well for huge datasets. See https://graphics.pixar.com/usd/docs/Usdz-File-Format-Specification.html
* Revit, Archicad, SketchUp, Rhino, CityEngine. Low priority: Tekla, Catia, 3ds Max, Blender