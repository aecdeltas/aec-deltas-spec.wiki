# Introduction

In our specification, the smallest unit of change is an **AEC object**. 

Such an object is simply a collection of key-value pairs describing an AEC-specific entity such as a _steel beam_, _window_, _slab_ etc., with its repsective properties such as an `id`, `length`, `fire_rating`, etc. However, we do not subscribe to any one specific data representation or encoding. That implies that the definition of an object can be based on anything such as an IFC Object but also a BHoM Object, a 3D Repo Object, a Speckle Object or any other representation as required. Ultimately, an object is simply a **binary blob** that some but not necessarily all applications would be able to decode, interpret and convert into their native representation of what the respective properties relate to.

Therefore, there is a need to maintain a set of **converters** that provide the necessary linkage between various representations of objects and their properties within the native applications. This will be achieved via a **look-up table** which defines the one-to-one mapping between the properties. For simplicity, we assume that each property only maps to one counterpart property in the receiving application and that not all properties necessarily need to be mapped across. After all, it is often the case that the receiving application is only interested in a subset of the object properties to achieve its specific function. Note that the [BHoM library](https://bhom.xyz/) by BuroHappold Engineering already contains such converters known as toolkits, see [https://github.com/BHoM](https://github.com/BHoM) for details.

#### Base Principles
* **A single object is the smallest unit of change.** Even if the smallest of properties on an object has been changed, the whole object needs to be flagged accordingly. For instance, a single vertex in a mesh change would require the whole mesh object to be updated.
* **All objects are immutable.** Any change on an object means the object has been modified, and thus a new object with a new ID/hash needs to be created to replace it and advance the revision further.
* **Each object has a unique and a shared ID.** Each object by definition requires a unique ID (UID) in order to uniquely identify it. In addition, it also requires a shared ID (SID) which is shared across various instances/revisions of the same object over time.
* **Not all objects have to have a visual representation.** There are objects that simply have no visual representation such as a renderable mesh attached. For instance, a steel beam can be represented by its `load capacity` and `length` in order to perform structural analysis calculations even though it would not be renderable directly as is.

# Delta

A **Delta (∆)**  is a set of objects that have been identified as either `created`, `deleted` or `updated` between two applications. The trivial example is an empty set `{}` whereby no change has been detected. **Differencing** or **_"diffing"_** for short is then the process of establishing the delta set of objects between two revisions or states of host applications holding the AEC information in memory.

In mathematical notation, we would write:
```
∆ = { C, D, U },
```
where `C`, `D` and `U` are sets of created/added, deleted and updated/modified AEC objects respectively. The naming convention was selected to closely follow the [CRUD (create, read, update and delete)](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) principles of persistent storage manipulation.

However, it is important to note that differencing itself can be implemented at two levels:
- **Level 1: Collection/object-level differencing.** Input are two collections and the result is a list of changed objects. This happens at the AEC Deltas middleware layer and is integral to our definition;
- **Level 2: Property-level differencing.**  Differencing of individual line-by-line properties only happens at the application layer and is left open to implementation as required by the receiving application. This, therefore, is not part of the AEC Deltas middleware but can be delivered on top.

Here, we only concentrate on the object-level differencing (Level 1). Objects are being freely exchanged but it is the application's responsibility to determine what happens with this information on the client side. For instance, the receiving application might decide to consume only some of the updates, ignore all of them or pass them on unmodified depending on the user requirements and input. Note that the source application is the one responsible for notifying what the deltas/changes are between itself and the receiving application.

## Delta payload Definition
> _Delta definition is currently a work in progress and might be updated in the future._

Each delta set should have the following base fields in order to properly identify the authorship and ownership of the information that is carried within.
- **Stream ID** - `uuid` unique ID in [RFC 4122 v4](https://tools.ietf.org/html/rfc4122) format (unique to each project)
- **Author** - `string`
- **Timestamp** - `time_t` timestamp in seconds from the Unix epoch
- **Diff** - `string` or `binary`
- **Cryptographic signature** - signed by a private key of the author, i.e. an [RSA cryptosystem](https://en.wikipedia.org/wiki/RSA_(cryptosystem)) of the delta itself

In a JavaScript notation, the encoding of a delta would look like this:
```js
delta = {
    "stream_id": <uuid>,
    "diff": <binary>
    "revision_from": from_id,
    "revision_to": to_id, // in upload from client, this is null
    "timestamp": <time_t>,
    "signature": <base64 AES string>,
    "sender": <string> // E.g. BHoM, 3D Repo, Speckle, etc.
}
```

### Diff - the diffing result

Each delta stream carries a specific binary diff that constitutes the diffing change.

The design of the AEC Deltas framework does not prescribe any specific diffing encoding, as the aim is to deliver the most flexible system possible.

Therefore, it is not necessarily enforceable that the receiving application will be able to interpret all of the supplied data. For instance, there is no guarantee that there always will be a one-to-one mapping between properties of steel beam in Revit vs Tekla.  
Therefore, an abstraction of the underlying specification is currently achieved via the BHoM Object Model, which provides low-level object definitions for the most common object types that are being exchanged in the AEC context, currently mostly structural analysis data with more being added, see here: https://github.com/BHoM/

Thus, a single diff shall have the following components:
```js
diff = {
  "toBeCreated": [ 
                 [ uid_1, sid_1, mesh_1, material/colour_1, metadata_1, authoring_tool_1, ... ], 
                 [ uid_2, sid_2, mesh_2, material/colour_2, metadata_2, authoring_tool_2, ... ], 
                 [ uid_3, sid_3, mesh_3, material/colour_3, metadata_3, authoring_tool_3, ... ], 
                 ... 
              ],
   "toBeDeleted": [ uid_4, uid_5, uid_6, ... ],
   "toBeUpdated": [ 
                 [ uid_7, sid_7, mesh_7, material/colour_7, metadata_7, authoring_tool_7, ... ], 
                 [ uid_8, sid_8, mesh_8, material/colour_8, metadata_8, authoring_tool_8, ... ], 
                 [ uid_9, sid_9, mesh_9, material/colour_9, metadata_9, authoring_tool_9, ... ], 
                 ... 
               ]
}
```

The three parts of the diffing dictionary may follow different naming conventions than the proposed one (e.g. new, old, modified; others). The fundamental concept that this convention expresses is that: the Delta container is a piece of information originated from a **source** and transmitted to a **destination**, and it's _the receiver end's responsibility to enact the changes described by the Delta_ (including verifying if it's a valid operation, in the case of the receiver being the Server). Hence the choice for the past tense for the three components.

## Revision payload

The user can decide whether to upload or download a Delta payload or a Revision payload. 

The revision payload consists in a full revision at a certain point in time. It could contain an entire model.

See also [Payloads types: client side VS server side diffing](https://github.com/aecdeltas/aec-deltas-spec/wiki/Payloads:-client-side-VS-server-side-diffing).

```js
revision = {
    "stream_id": <uuid>,
    "objects": <binary>
    "revision_id": id,
    "timestamp": <time_t>,
    "signature": <base64 AES string>,
    "sender": <string> // E.g. BHoM, 3D Repo, Speckle, Server
}
```

Download/upload of such a payload is generally envisioned to happen only when:

#### 1) a client does not hold any revision of a Stream on their local machine. 

For example, an user starts working on a model for the first time, while somebody else already worked on it on other machines. 

The user will need to to download the entire model at its latest revision.

#### 2) When a client wants to upload the first revision 
If a client created a model brand new (first revision) and wants to send it to the server so it's recorded in a new stream, the user will have to upload the entire revision.

#### 3) When a client wants the server to do the diffing (server-side diffing)
This can happen only if a client has downloaded only a part of a revision, for example through a query, and then modified that part. They now want a new revision to be saved on the server based on this.

The previous revision would have to be compared in its entirety with this client-side changes, because it is not possible to tell if the client's modifications on their queried objects did not affect other parts of the building.

This means that the the cost of the diffing will likely be large (the previous revision to be compared with the current changes might be large). Performing the diffing on the client side would take long for two reasons:
- the client would have to download the previous revision (big download)
- the client would have to perform the diffing on a big model (slow computation)

In this case, the client might wish to upload all the objects he possess and let the server do the diffing.

</br>
</br>

In all these cases, uploading an entire revision on a Server stream when there is already a previous revision means that the Server will have to take care of the diffing. See [Payloads types: client side VS server side diffing](https://github.com/aecdeltas/aec-deltas-spec/wiki/Payloads:-client-side-VS-server-side-diffing)

