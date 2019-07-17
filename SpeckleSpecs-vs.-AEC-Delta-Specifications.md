**Delta Object** as defined [here](https://github.com/aecdeltas/aec-deltas-spec/wiki/Delta-Specification)
```
delta = {
  "project_id": id
  "created": [ [ mesh, *material/colour, *metadata, <authoring tool>], [ mesh, *material/colour, *metadata], [ mesh, *material/colour, *metadata],... ],
   "deleted": [ hash1, hash2, hash3...],
   "updated":
   "version": [ from id, to id] // diff against which revisions
   "timestamp": 
   "signature": 
   "sender": <string> (BHoM,3D Repo, Speckle,...)
}
```
---
**Speckle Stream** as defined [here](https://speckleworks.github.io/SpeckleSpecs/#tocsspecklestream)

* The screenshot below is the result of the API request:<br />
`https://hestia.speckle.works/api/streams/ZcLOC798N/diff/aIDIxSoWR`

![](https://github.com/aecdeltas/aec-deltas-spec/blob/master/SpeckleDiff.PNG)

* In Speckle, a project "knows" what streams it contains but not a stream does not have a `project_id`

```
SpeckleStream = {
   "project_id":
   "created": inB
   "deleted": inA
   "updated": common
   "version": https://hestia.speckle.works/api/streams/ZcLOC798N/diff/aIDIxSoWR
   "createdAt": "YYYY-MM-DDTHH:mm:ss.sssZ"
   "updatedAt": "YYYY-MM-DDTHH:mm:ss.sssZ"
   "_id": <guid> (signature)
   "provenance": <string> (BHoM,3D Repo, Speckle,...)
   "applicationId": <guid> (BHoM,3D Repo, Speckle,...)
}
```



