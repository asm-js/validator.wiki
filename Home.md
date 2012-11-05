## Goals

### Absolute compatibility

  * all syntax should be valid JS
  * absolutely no divergence in behavior from existing JS engines

### Explicit opt-in

  * should be able to provide console information when validation fails
  * fallback behavior is execution in normal engine

### Statelessness

  * compiled code should carry no stateful environment
  * should be forwards-compatible with possible API for pre-compiling Worker-sendable code or caching pre-compiled code

### No pointless coercions

  * literals should never have coercions
  * as much as possible, avoid no-op coercions that only serve as annotations for the validator

### No implicit coercions between int and double

  * enforces desired performance model

### No bailouts

  * no operations should require dynamic guards that have to bail out to a different engine
  * the only interface to ordinary JS should be through very explicit touch points:
   * FFI function calls
   * coercions of results of FFI function calls

## Types

This is the type [poset](http://en.wikipedia.org/wiki/Partially_ordered_set) for asm.js:

![lattice](https://raw.github.com/dherman/asm.js/master/tex/subtypes.png)

The white boxes are types that can be exposed to external JavaScript; the gray boxes are types whose values cannot escape asm.js. The important properties of the gray types are:

  * their behavior is still completely correct when interpreted as regular JS
  * they can be given an internal representation in an optimizing JS engine that loses information that would be needed for general JS

### The `boolish` type

The `boolish` type elides the difference between what would ordinarily be JavaScript booleans and JavaScript numbers. Because these values are only observed in conditionals, their behavior is consistent with JavaScript (0 is treated as false, everything else as true). But we can implement them uniformly as integers internally, regardless of which JS type they actually represent. As a result they cannot be allowed to escape, because they have lost the information of which JS type they really are.

### The `int` type

This type represents a 32-bit integer whose sign is irrelevant and unknown. For asm.js internally, we don't track the sign of variables, parameters, or function results. Signs only show up on the types of particular arithmetic operations. The `int` type can't be exposed directly to JS, because JS distinguishes signed and unsigned values.
