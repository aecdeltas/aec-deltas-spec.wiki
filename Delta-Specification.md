# Introduction and Definitions

In our definition, the smallest unit of change is an **AEC object**. Such an object is simply a collection of key-value pairs describing an AEC-specific entity such as a _steel beam_, a _window_, a _slab_ etc., with its repsective properties such as an `id`, a `length`, a `fire rating`, etc. However, we do not subscribe to any one specific data representation or encoding. That implies that the definition of an object can be based on anything such as an IFC Object but also a BHoM Object, a 3D Repo Object, a Speckle Object or any other representation as required. Ultimately, an object is simply a **binary blob** that some but not necessarily all applications would be able to decode, interpret and convert into their native representation of what the respective properties relate to.

Therefore, there is a need to maintain a set of **converters** that provide the necessary linkage between various representations of objects and their properties within the native applications. This will be achieved via a look-up table which defines the one-to-one mapping between the respective properties. For simplicity, we assume that each property only maps to one counterpart property in the receiving application and that not all properties necessarily need to be mapped across. After all, it is often the case that the receiving application is only interested in a subset of the object properties to achieve its specific function.

#### Base Principles
* **A single object is the smallest unit of change.** Even if the smallest of properties on an object has been changed, the whole object needs to be flagged accordingly. For instance, a single vertex in a mesh change would require the whole mesh object to be updated.
* **All objects are immutable.** Any change on an object means the object has been modified, and thus a new object with a new ID/hash needs to be created to replace it and advance the revision further.
* **Not all objects have to have a visual representation.** There are objects that simply have no visual representation such as a renderable mesh attached. For instance, a steel beam can be represented by its `load capacity` and `length` in order to perform structural analysis calculations even though it would not be renderable directly as is.

## Deltas

A **Delta** is a set of objects that have been identified as either `added`, `deleted` or `modified` between two applications. The trivial example is an empty set `{}` whereby no change has been detected. **Differencing** or **diffing ** for short is then the process of establishing the delta set of objects between two revisions or states of host applications holding the AEC information in memory.

Diffing can be implemented at two levels:
- **Level 1: Collection/object-level diffing.** Input are two collections and the result is a list of changed objects. This happens at the AEC Deltas middleware layer and is integral to our definition;
- **Level 2: Property-level diffing.**  Differencing of individual line-by-line properties only happens at the application layer and is left open to implementation as required by the receiving application. This, therefore, is not part of the AEC Deltas middleware but can be delivered on top.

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

![scenario3b](https://user-images.githubusercontent.com/3008807/62529206-1e715780-b836-11e9-91e0-078037a95edc.png)

## Scenario 4

![scenario4](https://user-images.githubusercontent.com/3008807/62529407-7c05a400-b836-11e9-9a96-fec27e8bb752.png)

