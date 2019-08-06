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

## Scenario 0

Both sender and receiver are at the same revision.

## Scenario 1
![scenario1](https://user-images.githubusercontent.com/3008807/61866584-550db080-aecd-11e9-8733-49a6bfe199f3.png)


## Scenario 2
![scenario2](https://user-images.githubusercontent.com/3008807/61866701-900fe400-aecd-11e9-9496-74abe2e8e67b.png)

## Scenario 3a

![scenario3a](https://user-images.githubusercontent.com/3008807/62529096-e23df700-b835-11e9-86c7-7be5956b7f08.png)

## Scenario 3b

![scenario3b](https://user-images.githubusercontent.com/3008807/61886218-33c1ba00-aef7-11e9-8159-b2a7f5a7f1bd.png)