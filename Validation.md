> Data validation is the process of ensuring data [...] is both correct and useful.  
> It uses routines, often called "validation rules", [...] that check for correctness, meaningfulness, and security of data that are input to the system. The rules may be implemented through the automated facilities of a data dictionary, or by the inclusion of explicit application program validation logic of the computer and its application.
>
> _(from Wikipedia, [Data Validation](https://en.wikipedia.org/wiki/Data_validation))_

In AECDeltas, **validation** is defined as the _process of checking object properties against a certain predefined **validation ruleset**_.

The ruleset can be specified as an additional field in the payload, e.g.:
```js
delta = {
    [ ... ] // other properties
    "validation_ruleset" : <structured data>
}
```

Since the smallest unit of change is an AEC object, this ruleset can be designed as a **dictionary of rules** to be checked against certain **AEC object types**. For example:

```js
"validation_ruleset" = {
     "Revit_column" = { 
          "max_column_height" = 4,
          "min_column_height" = 2.7
     },
     "GSA_beam" = { 
          "allowed_cross_sections" = [UB, H, I],
          "min_depth" = 0.3
     },
}
```

### Defining rules of the AECDeltas validation process

AECDeltas validation process must adhere to the following points:

- The validation can be performed by both the client and the server.

- In order to trigger the validation process, the client that originates the payload must add a validation ruleset to the payload.

- The server **must** check if a validation ruleset is found in the payload. 
   - If a validation ruleset is found, the validation will have to be performed by the server as a first action just after the payload is received.  
   - The server must ensure that the validation is successful before they use the content of the payload to update the stream. 
   - If the validation fails on the server, a message must be returned to the client with the failed checks.

- The client **may or may not** enforce the validation prior to transmitting the payload to the server.
   - validation enforcement prior to sending can be configured by the individual clients. E.g. a client might decide that if a validation ruleset is defined, the validation is enforced before the upload; another can decide to upload anyway.

This means that there are two scenarios:

#### A) Validation performed by the client, just before sending the payload.

performs the validation before they are able to transmit the payload. .

If the client is sending a Delta payload, 

#### B) Validation performed by the server, as a first action after receiving the payload. 

When the server receives the payload, the server will have to perform the validation before it can use the content of the payload to update the stream. 





### Extent of the validation

If the payload is a Delta payload, the validation may be limited to the new and modified objects (not to the deleted ones). 

If the payload is a Revision payload, the validation will have to be performed on all objects.
