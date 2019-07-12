# Delta Specification

- Objects are always immutable
- A single object is the smallest unit of change
- Any change (even if a single parameter) on an object means a change and thus a new object with a new ID/hash needs to be created

Diffing is required at two levels:
- Level 1: Collection/object-level diffing - input are two collections and the result is a list of changed objects
- Level 2: Property-level (i.e. metadata, vertices, etc) diffing of individual line-by-line properties

Object level diffing only, objects are being exchanged and it is application-specific problem of what happens with this information at the client side.

Source application is the one responsible for notifying what the deltas/changes are.

Delta object:
- Author - string
- Timestamp
- Payload
- Signed by private key of the author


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

Flow: 
1. Check the status of the latest revision on the receiving application
  Reply revision id:
     - Option 1: you recognise the ID, and calculate the diff
     - Option 2: you do not recognise the ID, ask for all the revision IDs
     - Option 2.1: there is overlap and you calculate the diff to send over
     - Option 2.2: there is no overlap, ask for all the object IDs of your latest revision, then calculate the diff
1. Calculate the diff
1. Send the diff

```
a = [ mesh, *material/colour, *metadata]
```
