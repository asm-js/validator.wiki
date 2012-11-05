## Subtyping relation

This is the type [poset](http://en.wikipedia.org/wiki/Partially_ordered_set) for asm.js:

![lattice](https://raw.github.com/dherman/asm.js/master/tex/subtypes.png)

The white boxes are types that can be exposed to external JavaScript; the gray boxes are types whose values cannot escape asm.js. The important properties of the gray types are:

  * their behavior is still completely correct when interpreted as regular JS
  * they can be given an internal representation in an optimizing JS engine that loses information that would be needed for general JS

### The `boolish` type

The `boolish` type elides the difference between what would ordinarily be JavaScript booleans and JavaScript numbers. Because these values are only observed in conditionals, their behavior is consistent with JavaScript (0 is treated as false, everything else as true). But we can implement them uniformly as integers internally, regardless of which JS type they actually represent. As a result they cannot be allowed to escape, because they have lost the information of which JS type they really are.

### The `int` type

This type represents a 32-bit integer whose sign is irrelevant and unknown. For asm.js internally, we don't track the sign of variables, parameters, or function results. Signs only show up on the types of particular arithmetic operations. The `int` type can't be exposed directly to JS, because JS distinguishes signed and unsigned values.

### The `intish` type

This type represents the results of an integer operation that, in the JS semantics, can result in a non-integer (such as overflow on `+` or `*`, or floating-point results of `/`), but that results in the expected result of the integer operation when coerced via ToInt32 or ToUint32. This allows us to provide compositional type rules that deal separately with the integer operations (e.g., `+`) and their subsequent coercions (e.g., `|0`).