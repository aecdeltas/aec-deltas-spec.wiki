http://3drepo.github.io/3drepo.io/

https://speckleworks.github.io/SpeckleSpecs/

### Speckle Diff Endpoint

Diffing in speckle operates at an object collection level (speckle stream). 

**OpenAPI specification**: [link](https://speckleworks.github.io/SpeckleSpecs/#streamdiff) ([source](https://github.com/speckleworks/SpeckleSpecs/blob/master/paths/streams/%7BstreamId%7D_diff_%7BotherStreamId%7D.yaml))

Anatomy: 
```
https://hestia.speckle.works/api/streams/{streamId_A}/diff/{streamId_B})
                                             ^              ^
                                             |              |
                                         "Revision 4"   "Revision 2"
                                         eq. "inA"      eq. "inB"    
```

It produces [this response](https://hestia.speckle.works/api/streams/ZcLOC798N/diff/aIDIxSoWR):

```js
{
    "success": true,
    "objects": {
        "common": [
            "5d2e090831e15e1c74db6be0", // objectIds
            "5d2e090831e15e1c74db6be1"
        ],
        "inA": [
            "5d2e091b5586481bfb9cdbfa", // objectIds
            "5b058bcd49b3520b9a4701ba",
            // ...
        ],
        "inB": [
            "5d2e090831e15e1c74db6bdf", // objectIds
            "5d2e090831e15e1c74db6be2"
        ]
    },
    // ...
}
```

Equivalences with the current delta spec:

```js
{
   "project_id": n/a,
   "created": inB,
   "deleted": inA,
   "updated": common,
   "version": {
     from: streamId_A,
     to: streamId_B
   },
}
```

## Implementation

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
