![diagram](https://user-images.githubusercontent.com/3008807/67388684-0be30080-f591-11e9-8d44-e29dd2869fa1.png)

- Rhomberg DGN file to 3D Repo then to BHoM
- 3D Repo currently does not support object definitions directly, instead, it stores meshes with metadata

- Web sockets for event updates
- But direct requests for actual data retrieval



**Implementation of User Story 1.2**
- Dashboard to determine the cost
- Track Changes between model Revisions
- Record 3D & Data changes in models


![Power BI API Diagram](https://user-images.githubusercontent.com/19904513/73357221-dcc8e300-4293-11ea-965d-f39b8e1abee3.jpg)
## Custom Dashboard
Visualising your data comes in handy in making decisions or for monitoring the progress of your model. Visualise your project’s data through interactive dashboards using [Power BI](https://powerbi.microsoft.com/en-us/).
![Dashboard](https://user-images.githubusercontent.com/19904513/73350573-35dd4a80-4285-11ea-829a-9b6741d8133c.jpg)
## 3D Model 
![Tunnel - Rev02](https://user-images.githubusercontent.com/19904513/73350715-776df580-4285-11ea-88ee-780bebc56de0.jpg)

Detect and visualise model changes in a 3D environment. Model comparison is based solely on geometry and object IDs are not taken into account. Geometrical model changes are visualised as following:
- Green for anything Added
- Red for anything Deleted
<p align="center">
  <img src="https://user-images.githubusercontent.com/19904513/73351084-32968e80-4286-11ea-8834-9d61b6888d6a.gif">
</p>

## 3D Diff (in 3D repo)
![3D Diff](https://user-images.githubusercontent.com/19904513/73351525-1d6e2f80-4287-11ea-95cc-c9af5a820cb5.jpg)
## Model Data
3D Model contains metadata at an object level. Any custom and default data is exported from the authoring tool. You can access this data via a web browser or using APIs.
 
![Element Data](https://user-images.githubusercontent.com/19904513/73351750-966d8700-4287-11ea-8077-f40655deb308.jpg)

## 3D Repo API
[3D Repo’s API](https://3drepo.github.io/3drepo.io/) allows access and interaction with the wealth of data stored on 3D Repo’s servers. In fact, the API is utilised by 3D Repo’s online interface, meaning that all of the functionalities seen there can also be accessed via the API.
You can query any of your models for their [metadata](https://3drepo.github.io/3drepo.io/#api-Meta) and filter through various revisions, should there be any. In this particular case, we will perform GET Request for the 'Get all metadata' and 'Get all metadata by revision'. Response to our API call will be a serialised JSON. 

![API Call Metadata All](https://user-images.githubusercontent.com/19904513/73351939-f3693d00-4287-11ea-8af1-de490e29f882.jpg)
![Get Metadata of a Specific revision](https://user-images.githubusercontent.com/19904513/73351964-03811c80-4288-11ea-91e5-0d2cb637f1aa.jpg)

## Power BI Query
In order to establish a live link between 3D Repo's database and Power BI, you will need to create a new Query. In this case, you will get data from Web and for the URL link, you can use a href link (URL) as written in the [API Docs](https://3drepo.github.io/3drepo.io/#api-Meta-getAllMetadata). In order to highlight the difference (Delta) between revisions, we will need to perform the following GET Requests:
- api1.www.3drepo.io/api/_teamspace_/_model_/revision/master/head/meta/all.json?key=_APIKey_
- api1.www.3drepo.io/api/_teamspace_/_model_/revision/_rev_/meta/all.json?key=_APIKey_

To perform a client-side diffing, you can append 'Get all metadata by revision' query (revision 01) to the 'Get all metadata' table (the latest model revision/revision 02. When merging the results of both API queries into a single table (All Metadata), ensure that you add a custom field 'Revision' with the relevant value attributed to each row. This way you will be able to distinguish revisions.

![Web API Request](https://user-images.githubusercontent.com/19904513/73351597-41ca0c00-4287-11ea-8b19-a69aa8514338.jpg)
![Query Table](https://user-images.githubusercontent.com/19904513/73351622-50b0be80-4287-11ea-8750-5f8f2e06ed1a.jpg)

## Calculated Value (client-side diffing)
Create a new quick measure in your Power BI Fields to highlight the change between revisions. In this example, we will calculate the Volume Difference of each element by querying 'Element:Volume' parameter value.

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

---

## SpeckleViz (Project Architecture)

[SpeckleViz](https://speckle.systems/docs/web/speckleviz) has been implemented to help users getting a better understanding of the data flow of a specific Speckle Project across users, streams and documents. As SpeckleViz directly reflects how your Streams are organized and relate to each other within a same Speckle Project, it will make more sense if your Streams have been created, named and organized in a meaningful way.

### Where to find the graph
  - You can simply find the graph at the <b>bottom of your Speckle Project's page</b>.
  - Depending on how many Streams are contained within the Project and how many users have read/write access, the graph might take a few seconds to generate itself. So please be patient if you see a blank canvas at first.

![where](https://user-images.githubusercontent.com/22736626/73865291-eecdf700-483a-11ea-88e2-ec67e4b2d960.png)

### Overview
The SpeckeViz interface is divided into 2 main parts: the control interface (composed of the main toolbar, the time range slider and the tag query selector) and the graph canvas itself. Each of these is further explained throughout the next sections.

![specklevizinterface2](https://user-images.githubusercontent.com/22736626/73865537-5421e800-483b-11ea-952c-0ac8a9eee07e.png)

#### Toolbar
To interact with the graph, your main weapon of choice is the toolbar, located above the interface. Each command is further explained throughout the next sections.

![toolbarclientgraph](https://user-images.githubusercontent.com/22736626/73865969-f93cc080-483b-11ea-9674-c7f740dde388.png)

#### How to read the graph
- Circle nodes represent <b>Senders</b> 🚀 and <b>Receivers</b> 📡 (a.k.a local clients)
- Square nodes represent <b>Streams</b> 🛰️📦 (a.k.a a box of data on the cloud)
- 🚀--->🛰️📦 This pattern represents data that has been shared to a <b>Stream</b> by a user through a <b>Sender</b>
- 🛰️📦--->📡 This pattern represents data that has been retrieved by a user from a <b>Stream</b> through a <b>Receiver</b>
- 🚀--->🛰️📦--->📡 This pattern is the sum of the two patterns above...
- Generally, both nodes and edges are coloured according to their ```createdAt``` timestamps (dark blue for the newest created, light grey for the oldest). The edge's thickness corresponds to the number of objects being transferred through the respective stream.

![oldNew](https://user-images.githubusercontent.com/22736626/73866009-05c11900-483c-11ea-8b96-8d687fdc5c7b.PNG)





