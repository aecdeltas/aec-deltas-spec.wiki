> Data validation is the process of ensuring data [...] is both correct and useful.  
> It uses routines, often called "validation rules", [...] that check for correctness, meaningfulness, and security of data that are input to the system. The rules may be implemented through the automated facilities of a data dictionary, or by the inclusion of explicit application program validation logic of the computer and its application.
>
> _(from Wikipedia, [Data Validation](https://en.wikipedia.org/wiki/Data_validation))_

In AECDeltas, **validation** is defined as the _process of checking object properties against a certain predefined **validation ruleset**_.

## Definition of the validation Payload

The validation ruleset can be defined as an additional object to be uploaded to the Stream. 

Its schema is the following:

```js
"validation_ruleset" = {
    "name" : <string>
    "validationRuleset_id": <uuid>                
    "rules" : <structured data>      // all validation rules, see below
    "enforce_validation" : <bool>,   // if true, server *must* validate and can update the stream only on success
    "from_revision" : <string>,      // if present, validation will be done only on objects created from this revision onwards
    "timestamp": <time_t>,           // time of latest update of the validation_ruleset
    "signature": <base64 AES string>,
    "sender": <string>               // Client used by the author, e.g. BHoM, 3D Repo, Speckle, etc.
}
```

Note the presence of:
- an `enforce_validation` boolean. This indicates whether the validation must be enforced. If `false`, validation is not enforced when updating the stream revision. This allows for storing the data regardless of the validation success;
- a `from_revision` identifier . This decides whether to retroactively apply the validation on old objects or not.

Since the smallest unit of change is an AEC object, the `rules` can be designed as a **dictionary of rules** to be checked against certain **AEC object types**. A better definition of this can be read [in the dedicated paragraph](#implementation-of-the-validation-process). The following is just an example to explain the concept:

```js
"rules" = {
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

In this example, when the validation process is triggered, the following checks will be done:
- all objects of type `Revit_column` must have a `colum_height` property that is between 2.7 and 4
- all objects of type `GSA_beam` must have a `cross_section` which is one of the types `UB`, `H`, `I` and a minimum depth of `0.3`.

Further elaboration on the ruleset definition can be read in the [Implementation of the validation process](#implementation-of-the-validation-process) paragraph.

## Requirements of the AECDeltas validation process

AECDeltas validation process must adhere to the following requirements.

### General validation requirements

1. A `validation_ruleset` object may or may not exist in a Stream Revision. 

2. It is responsibility of a client to defined and uploaded a `validation_ruleset` object.

3. It follows that if the validation is to be performed, a `validation_ruleset` must exist in the Stream Revision that is the target of the validation.

4. The validation_ruleset may or may not include a `from_revision` identifier. If it does not include it, the validation checks will be applied on all objects in the Stream Revision. Otherwise, the checks will be applied only on object from a the specified Revision onwards.

2. The validation_ruleset is an object to which the concept of the Delta applies. I.e. It is possible to modify the validation rules as a project goes forward – which is a common scenario. 
   - Addendum: when property-level diff will be supported by the AECDeltas specification, it will be possible to trace back how the rules were modified and who modified them.

3. There can be only one `validation_ruleset` object in a Stream Revision. If there is more than one, only the validation ruleset with the most recent timestamp will be considered.

4. The validation may be performed by both the client and the server. I.e. whoever possesses an AEC object and a validation_ruleset should be able to implement their validation function based on the rules explained in the [Implementation of the validation process](#implementation-of-the-validation-process) paragraph.

### Server-side validation requirements
1. The validation of a certain Stream Revision against a `validation_ruleset` existing in that Stream Revision may be triggered at any moment through a dedicated REST API Endpoint. More details in the REST API specification.

2. When any Delta payload is received, the server **must** check if a `validation ruleset` is present and whether it the `enforce_validation` boolean set to `true`. In that case, the server must ensure that the validation is successful before they can use the content of the payload to update the stream. 

3. In all cases where the validation fails on the server, a message must be returned to the client with the failed checks.

### Client-side validation requirements

- The client **may or may not** enforce the validation prior to transmitting the payload to the server. 
- Validation enforcement prior to sending can be configured by the individual clients. 
- If the validation is not enforced on the client nor on the server, the payload must be sent anyway so it can be stored.
   - The validation may be triggered later through the dedicated REST API endpoint.

E.g. a client might decide that if a validation ruleset is defined, the validation is enforced before the upload; another can decide to upload anyway.

This allows the user to store the data regardless of the validation success. 
This may well cause that certain Revision do not pass all validation checks, but this should be allowed if desired.

### Required extent of the validation

- If the payload is a Delta payload, the validation may be limited to the **new** and **modified** objects (not to the deleted ones). 

- If the payload is a Revision payload, the validation will have to be performed on all objects.

## Implementation of the validation process

The validation process can be implemented as a function that simply goes through the objects and performs some _specific checks_ as specified by the validation ruleset. Different checks correspond to specific **kinds of Data Validation**.

The AECDeltas specification defines a few different kinds of Data Validation:

1. Data type validation
2. Range and constraint validation
3. Structured validation

### 1. Data type validation
The data type validation is triggered if a `type` field is encountered. 

It checks that the type of the object corresponds to the type specified in the ruleset.

Taking the example of a Revit Column, a client might wish to ensure that the column type is [AnalyticalModelColumn](https://www.revitapidocs.com/2017/d586b341-f687-9d90-e96d-255806b7d4fc.htm):
```js
"validation_ruleset" = {
     "Revit_column" = { 
         "type" = "Autodesk.Revit.DB.Structure.AnalyticalModelColumn"
     },
```

### 2. Range and constraint validation
May examine user input for consistency with a minimum/maximum range, or consistency with a test for evaluating a sequence of characters, such as one or more tests against regular expressions. For example, a beam cross section type must be among the UK standard sections.

For this check to be done by the validation function, a valid property type name must be specified for the given object type. 

### 2.1. Single constraint value
Again taking a theoretical Revit column, if a validation is given as:

```js
"validation_ruleset" = {
     "Revit_column" = { 
         "column_height" = ["single", 4]
     },
```

this means that if `column_height` is a recognised property of the `Revit_column` object, then its value must be 4 (`"single"` value).

### 2.2. Range constraint
The same check could be applied for ranges of values. 

If "Range" is specified as the first item of the ruleset values, like:

```js
"validation_ruleset" = {
     "Revit_column" = { 
         "column_height" = ["Range", 2.7, 4]
     },
```

then this means that if `column_height` is a recognised property of the `Revit_column` object, then its value must in a range between 2.7 and 4 (inclusive).

### 2.3. Tuple constraint
The same check could be applied for tuple of values by specifying `"Tuple"`:

```js
"validation_ruleset" = {
     "Revit_column" = { 
         "cross_section" = ["UB", "H", "I"]
     },
```

this means that if `cross_section` is a recognised property of the `Revit_column` object, then its value must one of `"UB"`, `"H"`, `"I"`.