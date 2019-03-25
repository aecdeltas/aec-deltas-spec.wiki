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


## BuroHappold 
Technical Requirements:

* Any new adapter interface/protocol will need to provide both server/client and also server-less behavior as required by end user.
Requires replicated architecture of the server for when off-line (queuing of CRUD/IO operations to then be pushed when back online);
* user is in control to work locally or push to server for remote access;
* Object History is recorded;
* Infrastructure to enable (and not preclude) full version control must also be possible
* Object level diffing (reduction of payload);
* combined with Object property level comparisons;
    * the combination of which allows the potential for efficient comparisons/diffing with inclusion of tolerances also; 
* data format for protocol should be flexible and allow completely schema-less data - minimal requirements on header/diff for each data packet to be a technical implementation requirement and thus no such formatting requirements should be imposed as a bare minimum for the end user;
* However in addition - possibility that conforming to a defined schema will enable further capability of system (i.e. extraction of a geometry property(s) or predefined metadata schema?!);
* The format for diffing/comparison maybe dependent on the data type? See above;
* objective to minimise payload on each push;
    * store snapshots vs diffs vs actions of user;
* Following the latter of the above - storing actions of user, combined with data source etc. to enable "Data flow tracking/query/viz";

## UCL

As a knowledge provider partner, UCL puts forward the following that can serve as a base/prior work for the future development of the user requirements above & those mentioned in the grant work packages. The below are not "user requirements" per se, but more "technical requirements/background" based on the [speckle platform](http://github.com/speckleworks) which was previously developed as part of UCL within an H2020 grant. 

### On WP3 (Delta Container Specification)
- Authorship: the speckle server implements a [discretionary access control](https://en.wikipedia.org/wiki/Discretionary_access_control) layer that assigns an owner to each created resource (object, object collection, etc.). This is implemented via the speckle's api authentication mechanism. 
- Encryption (SSL) is usually handled by the proxy server using standard `letsencrypt` certificates (and is not part of the implementation) 
- Encryption at rest is usually handled by the database (mnogodb) deployment (and is not part of the implementation). See the [following documentation](https://docs.mongodb.com/manual/core/security-encryption-at-rest/).
- Regarding container specification: see below.

### On WP4 (REST API specification): 

Speckle already has an api contract written in OpenApi v3, coupled with generated documentation of the endpoints. 
- CRUD definitions: 
- Objects can be found [here](https://speckleworks.github.io/SpeckleSpecs/#speckle-objects)
- Streams (object collections) can be found [here](https://speckleworks.github.io/SpeckleSpecs/#speckle-streams)
  
Delta updates and diffing is currently managed at the client level and operate on the object collection rather than individual objects. These can be enhanced to contain more granular update notifications about single/multiple delta updates.

Nevertheless, it is important to note that various client (CAD software) implementations will require different types of diffing to occur based, hence we recommend not implementing these behaviours server-side beyond a common-sense approach. 

### On WP5 (server architecture)

Publisher-subscriber design:
- The speckle server exposes both the REST API mentioned above, as well as a WS server
- All clients connect as either publishers or subscribers to the WS server on a resource-based classification, given permission access levels.
- The server propagates messages to all subscribers, but is also able to handle individual client-to-client messages. 

Distributed architecture: The speckle server is stateless - all api calls are authenticated and WS messages are coordinated across all server instances.

### Other notes: 

#### Data Schemas/Standards

- Speckle is [schema agnostic](https://speckle.works/log/schemasandstandards/), supporting out of the box several object models developed internally by various companies.
- Furthermore, there is a planned integration with the [BHoM](http://bhom.xyz) object model.

### Links: 
- [Speckle Server](https://github.com/speckleworks/SpeckleServer)
- [Speckle Api Specifications](https://speckleworks.github.io/SpeckleSpecs/#speckle)
- Speckle Client Integrations:
  - [Rhino & Grasshopper](https://github.com/speckleworks/SpeckleRhino)
  - [Dynamo](https://github.com/speckleworks/SpeckleDynamo)
  - Revit, Unity, GSA, and others are WIP 
