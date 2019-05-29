- Objects are always immutable
- A single object is the smallest unit of change
- Any change (even if a single parameter) on an object means a change and thus a new object with a new ID/hash needs to be created

Diffing is required at two levels:
- Level 0: stream-level diffing of multiple objects
- Level 1: object-level diffing of immutable objects
- Level 2: property-level diffing of individual line-by-line properties