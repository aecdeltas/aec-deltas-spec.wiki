```
delta = {
  "project_id": id
  "created": [ [ mesh, *material/colour, *metadata, <authoring tool>], [ mesh, *material/colour, *metadata], [ mesh, *material/colour, *metadata],... ],
   "deleted": [ hash1, hash2, hash3...],
   "updated": [ [ mesh, *material/colour, *metadata], [ mesh, *material/colour, *metadata], [ mesh, *material/colour, *metadata]]
   "version": [ from id, to id] // diff against which revisions
   "timestamp": 
   "signature": 
   "sender": <string> (BHoM,3D Repo, Speckle,...)
}
```

```
SpeckleStream = {
  "project_id": id
  "created": [ [ mesh, *material/colour, *metadata, <authoring tool>], [ mesh, *material/colour, *metadata], [ mesh, *material/colour, *metadata],... ],
   "deleted": [ hash1, hash2, hash3...],
   "updated": [ [ mesh, *material/colour, *metadata], [ mesh, *material/colour, *metadata], [ mesh, *material/colour, *metadata]]
   "version": https://hestia.speckle.works/api/streams/ZcLOC798N/**diff**/aIDIxSoWR
![](https://github.com/aecdeltas/aec-deltas-spec/blob/master/SpeckleDiff.PNG)
   "timestamp": 
   "signature": 
   "sender": <string> (BHoM,3D Repo, Speckle,...)
}
```
![](https://github.com/aecdeltas/aec-deltas-spec/blob/master/SpeckleDiff.PNG)

