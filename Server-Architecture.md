![diagram](https://user-images.githubusercontent.com/3008807/67388684-0be30080-f591-11e9-8d44-e29dd2869fa1.png)
BHoM library provides API hooks to both Speckle Works via the [Speckle_Toolkit](https://github.com/BHoM/Speckle_Toolkit) and 3D Repo via the [3DRepo_Toolkit](https://github.com/BHoM/3DRepo_Toolkit) as per the diagram above.

A number of considerations have to be taken into account in order to deliver a feasible server architecture that will support various user stories and technologies.

For instance:
- To support Bentley DGN file format, the file would need to be uploaded to 3D Repo which will then populate the relevant data structures in BHoM;
- 3D Repo currently does not support object definitions directly, instead, it stores meshes with metadata and transformation matrices above them;
- Web sockets should be used for event updates;
- However, direct requests should be used for actual data retrieval.

# Server Integration

For an overall server architecture and requirements we are relying on "User Story 1.2" as a suitable example:

_As an **Estimator**, I want to **create a model view on the design scope** so that I can **bring it into an estimation software and create a cost estimate**._

![Power BI API Diagram](https://user-images.githubusercontent.com/19904513/73357221-dcc8e300-4293-11ea-965d-f39b8e1abee3.jpg)

**The main requirements are:**
- Dashboard to determine the cost
- Track Changes between model Revisions
- Record 3D & Data changes in models

## 3D Repo API
As part of the AEC Delta Mobility project, we have designed a detailed [REST API specification](https://github.com/aecdeltas/aec-deltas-spec/wiki/REST-API).

[3D Repo’s API](https://3drepo.github.io/3drepo.io/) implementation allows access and interaction with the wealth of data stored server-side. In fact, the API is also utilised by 3D Repo’s online interface.
BIM models can be queried for their [metadata](https://3drepo.github.io/3drepo.io/#api-Meta) and filtered through various revisions over time. In this particular example, we will perform a GET Request for the 'Get all metadata' and 'Get all metadata by revision' scenarios respectively. Response to the API call will be a serialised JSON. 

![API Call Metadata All](https://user-images.githubusercontent.com/19904513/73351939-f3693d00-4287-11ea-8af1-de490e29f882.jpg)
![Get Metadata of a Specific revision](https://user-images.githubusercontent.com/19904513/73351964-03811c80-4288-11ea-91e5-0d2cb637f1aa.jpg)

In the next phase of the project, 3D Repo will expose new end-points to retrieve individual meshes per object in order to provide direct conversion to BHoM library and further processing throughout.

## Custom Dashboard
Visualising data becomes useful in decision making or for monitoring the progress of a model. Visualisation of the data itself can also be achieved through interactive dashboards using [Power BI](https://powerbi.microsoft.com/en-us/) such as the example below. This is achieved using the same API.

![Dashboard](https://user-images.githubusercontent.com/19904513/73350573-35dd4a80-4285-11ea-829a-9b6741d8133c.jpg)

## 3D Model 
As an example, we are using two revisions of a rail tunnel which experiences bending as well as elevation changes throughout its length. This makes it an interesting use case for our demonstration of how the server architecture can be managed.

![Tunnel - Rev02](https://user-images.githubusercontent.com/19904513/73350715-776df580-4285-11ea-88ee-780bebc56de0.jpg)

The desired task is to detect and visualise model changes in a 3D environment. In the case of 3D Repo, the model comparison is based solely on geometry. In other words, the underlying object IDs are not taken into account so that any two revisions regardless of file or data format can be compared easily. Geometrical model changes are visualised as follows:
- Green for volumetric additions
- Red for volumetric deletions
<p align="center">
  <img src="https://user-images.githubusercontent.com/19904513/73351084-32968e80-4286-11ea-8834-9d61b6888d6a.gif">
</p>

### 3D Diff (in 3D Repo)
The resulting visualisation is fully interactive and computed in real-time client side. The downside of this approach is that the entire revision and not purely a delta has to be transmitted over the internet.

![3D Diff](https://user-images.githubusercontent.com/19904513/73351525-1d6e2f80-4287-11ea-95cc-c9af5a820cb5.jpg)

## Model Data
In addition, BIM 3D models contain metadata at an object level. Any custom and default data is exported from the authoring tool and accessed through a web browser or using APIs as shown below:
 
![Element Data](https://user-images.githubusercontent.com/19904513/73351750-966d8700-4287-11ea-8077-f40655deb308.jpg)



## Power BI Query
In order to establish a live link between the server and Power BI, a new Query has to be created. In this case, data is obtained from the Web and with an href link (URL) as written in the [API Docs](https://3drepo.github.io/3drepo.io/#api-Meta-getAllMetadata). The Delta difference between revisions is achieved using the following GET Requests:

```JavaScript
api1.www.3drepo.io/api/_teamspace_/_model_/revision/master/head/meta/all.json?key=_APIKey_
api1.www.3drepo.io/api/_teamspace_/_model_/revision/_rev_/meta/all.json?key=_APIKey_
```

To perform a client-side differencing, one can append 'Get all metadata by revision' query (revision 01) to the 'Get all metadata' table (the latest model revision/revision 02. When merging the results of both API queries into a single table (All Metadata), it is necessary to ensure that a custom field 'Revision' with the relevant value attributed to each row is added. This way it is possible to distinguish the revisions.

![Web API Request](https://user-images.githubusercontent.com/19904513/73351597-41ca0c00-4287-11ea-8b19-a69aa8514338.jpg)
![Query Table](https://user-images.githubusercontent.com/19904513/73351622-50b0be80-4287-11ea-8750-5f8f2e06ed1a.jpg)

## Calculated Value (client-side diffing)
It is also possible to perform client-side differencing by creating a new quick measure in your Power BI Fields to highlight the change between revisions. In this example, we calculate the Volume Difference of each element by querying 'Element:Volume' parameter value.

<pre>
Volume Difference = 
VAR __BASELINE_VALUE =
	CALCULATE(
		SUM('All Metadata'[Element:Volume]),
		'All Metadata'[Revision] IN { "Rev01" }
	)
VAR __MEASURE_VALUE = SUM('All Metadata'[Element:Volume])
RETURN
	IF(NOT ISBLANK(__MEASURE_VALUE), __MEASURE_VALUE - __BASELINE_VALUE)
</pre>

<p align="center">
  <img src="https://user-images.githubusercontent.com/19904513/73351677-73db6e00-4287-11ea-81c5-aadbcec1f3eb.gif">
</p>


---

## 3D Diff (in Speckle)


Revision_A:

![MeshPartial](https://user-images.githubusercontent.com/22736626/73766138-8107c980-476d-11ea-8132-16c072b8741c.jpg)

Revision_B:

![MeshAll](https://user-images.githubusercontent.com/22736626/73766135-8107c980-476d-11ea-87b5-ecee65313f20.png)

Diffing between Revision_A and Revision_B:

![MeshDiff](https://user-images.githubusercontent.com/22736626/73766137-8107c980-476d-11ea-9715-716fa165bcd2.jpg)

![SpeckleDiff_lowres](https://user-images.githubusercontent.com/22736626/73871641-1d050400-4846-11ea-83b0-c6d0b3270018.gif)

The diffing response (between Revision_A and Revision_B) as specified in the [REST API](https://github.com/aecdeltas/aec-deltas-spec/wiki/REST-API#get-delta-between-two-revisions-diff-revisions) has been implemented [here](https://github.com/aecdeltas/SpeckleServer/blob/master/app/api/streams/StreamDelta.js). Calling `http://{server.com}/api/streams/{streamId}/delta/{streamId}` produces the following response:

```js
{
	"success": true,
	"revision_datetime": "2/4/2020, 4:15:41 PM",
	"autor": {
		"name": "Paul",
		"surname": "Poinet",
		"_id": "5dfa34188b094663fcd94381",
		"email": "poinetp@gmail.com",
		"company": "UCL"
	},
	"delta": {
		"created": [530 items],
		"deleted": [],
		"common": [3401 items]
	},
	"revision_A": {
		"id": "Zt0Jg36lp",
		"updatedAt": "2/4/2020, 3:08:00 PM",
		"sender": "Grasshopper"
	},
	"revision_B": {
		"id": "F9UVibS-C",
		"updatedAt": "2/4/2020, 3:08:00 PM",
		"sender": "Grasshopper"
	}
}
```

Endpoint call from the .NET client in Rhino:

![DiffNET](https://user-images.githubusercontent.com/22736626/74047652-a17f9000-49c8-11ea-879c-da2e58b70ced.PNG)

---

## SpeckleViz (Project Architecture)

[SpeckleViz](https://speckle.systems/docs/web/speckleviz) has been implemented to help users getting a better understanding of the data flow of a specific Speckle Project across users, streams and documents. As SpeckleViz directly reflects how your Streams are organized and relate to each other within a same Speckle Project, it will make more sense if your Streams have been created, named and organized in a meaningful way.

### Where to find the graph
  - You can simply find the graph at the <b>bottom of your Speckle Project's page</b>.
  - Depending on how many Streams are contained within the Project and how many users have read/write access, the graph might take a few seconds to generate itself. So please be patient if you see a blank canvas at first.

![where](https://user-images.githubusercontent.com/22736626/73865291-eecdf700-483a-11ea-88e2-ec67e4b2d960.png)

---

### Overview
The SpeckeViz interface is divided into 2 main parts: the control interface (composed of the main toolbar, the time range slider and the tag query selector) and the graph canvas itself. Each of these is further explained throughout the next sections.

![specklevizinterface2](https://user-images.githubusercontent.com/22736626/73865537-5421e800-483b-11ea-952c-0ac8a9eee07e.png)

---

#### Toolbar
To interact with the graph, your main weapon of choice is the toolbar, located above the interface. Each command is further explained throughout the next sections.

![toolbarclientgraph](https://user-images.githubusercontent.com/22736626/73865969-f93cc080-483b-11ea-9674-c7f740dde388.png)

---

#### How to read the graph
- Circle nodes represent <b>Senders</b> 🚀 and <b>Receivers</b> 📡 (a.k.a local clients)
- Square nodes represent <b>Streams</b> 🛰️📦 (a.k.a a box of data on the cloud)
- 🚀--->🛰️📦 This pattern represents data that has been shared to a <b>Stream</b> by a user through a <b>Sender</b>
- 🛰️📦--->📡 This pattern represents data that has been retrieved by a user from a <b>Stream</b> through a <b>Receiver</b>
- 🚀--->🛰️📦--->📡 This pattern is the sum of the two patterns above...
- Generally, both nodes and edges are coloured according to their ```createdAt``` timestamps (dark blue for the newest created, light grey for the oldest). The edge's thickness corresponds to the number of objects being transferred through the respective stream.

![oldNew](https://user-images.githubusercontent.com/22736626/73866009-05c11900-483c-11ea-8b96-8d687fdc5c7b.PNG)

---

- The pink clusters group the local clients per software file, or document. Below, a Grasshopper session contains two Speckle Receivers and one Speckle Sender. For now, each type of document is represented by a logo, such as:
    - <b>Grasshopper:</b> 🦗
    - <b>Rhino3D:</b> 🦏
    - <b>Dynamo:</b> 🔧
    - <b>GSA:</b> 💎

![clusterDoc](https://user-images.githubusercontent.com/22736626/73866404-b5968680-483c-11ea-922d-36304dc3ac3d.PNG)

---

- The blue clusters group the local clients per user. The user's initials and company are exposed. Below, someone from UCL instantiated 5 Speckle Receivers and 3 Speckle Senders.

![clusterUser](https://user-images.githubusercontent.com/22736626/73866628-145c0000-483d-11ea-88a6-24b9d9a15832.PNG)

---

### How to interact with the graph

- You can drag nodes around! Just hold left click on a node and drag it around.

![moveNode](https://user-images.githubusercontent.com/22736626/73866690-3190ce80-483d-11ea-9159-01e910d241ac.gif)

---

- You can zoom in and zoom out by using the scroll wheel, and pan by holding left click on the background canvas and moving your mouse around it. If your graph disappears, you can still click on the GPS button situated on the toolbar, which will re-center it!

![scrollpanzooom2](https://user-images.githubusercontent.com/22736626/73866772-52f1ba80-483d-11ea-86d5-9f1ce2f4d239.gif)

---

- As mentioned above, the clients are grouped either by Document GUID or User GUID. You can switch between the two by using the toggle switch situated on left side of the toolbar.

![switchGroups](https://user-images.githubusercontent.com/22736626/73867345-75d09e80-483e-11ea-8d9f-93f1a56a1eaa.gif)

---

- Use the slider on the right side of the toolbar to expand/collapse the clusters. This might be useful to disentangle the wires and zoom in on a particular cluster.

![expandcollapse](https://user-images.githubusercontent.com/22736626/73867383-84b75100-483e-11ea-8911-5003e02af12a.gif)

---

- Right clicking on a stream will trigger a context menu from which you can:
    - view the stream within the viewer app
    - view the stream within the admin app
    - view the stream's raw data
    - view the stream's related client's raw data

![streamMenu](https://user-images.githubusercontent.com/22736626/73867423-9862b780-483e-11ea-84b0-0488fabb91f1.png)

---

- Use the slider below the toolbar to select and highlight a specific timeframe of your project!

![timerange](https://user-images.githubusercontent.com/22736626/73867576-dfe94380-483e-11ea-881b-24c2c482925d.png)
![inspectTimeFrame](https://user-images.githubusercontent.com/22736626/73867573-deb81680-483e-11ea-83d0-dd456f3bb730.gif)

When dragging the slider, a badge below it will update and inform you on the number of streams comprised within the specified time range. Clicking on the button itself will open the viewer interface within which the selected streams will be aggregated.

![inspectTimeFrameSnap](https://user-images.githubusercontent.com/22736626/73867632-f1cae680-483e-11ea-8663-1e7048b4bb49.png)

---

- If you modify your project in any way (by adding/removing streams to it, for example), you might want to hit the refresh button situated on the toolbar as the graph <b>won't listen for changes and therefore won't update automatically</b>.

![refresh](https://user-images.githubusercontent.com/22736626/73867688-05764d00-483f-11ea-95a8-08acf6222620.gif)

---

- It is possible to anchor/release the graph by clicking on these icons situated on the toolbar.

![fixrelease](https://user-images.githubusercontent.com/22736626/73867820-38b8dc00-483f-11ea-8b34-88c30c87b715.gif)

---

- You can query streams by tag(s) (which you previously set through the management interface) with the search bar situated below the time range slider.

![queryselector](https://user-images.githubusercontent.com/22736626/73867912-6f8ef200-483f-11ea-8984-e888ed7edfb8.png)

---

- The graph's layout and edges display can be customized through the toolbar buttons ```EDGES DISPLAY``` and ```GRAPH LAYOUT```. Regarding the edges display, you can choose between ```Line```, ```Arc```, ```Diagonal Horizontal```, ```Diagonal Vertical``` and ```Diagonal Smart```. You can also set the overall graph's layout as ```Free```, ```Horizontal``` or ```Vertical```

![layouts](https://user-images.githubusercontent.com/22736626/73868044-af55d980-483f-11ea-984c-859b7033bddd.gif)

---

- Finally, you can save your graph as .PNG and share it with your team!

![saveaspng](https://user-images.githubusercontent.com/22736626/73868065-be3c8c00-483f-11ea-930e-996cbd5befee.gif)

---

### Example
[This video](https://vimeo.com/373740855) showcases how the graph can be deployed onto a design data set, from design to fabrication stages.


