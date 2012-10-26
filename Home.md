## Types

This is the type lattice for asm.js:

![lattice](https://raw.github.com/dherman/asm.js/master/tex/type-lattice.png)

The white boxes are types that can be exposed to external JavaScript; the gray boxes are types whose values cannot escape asm.js. The important properties of the gray types are:

  * their behavior is still completely correct when interpreted as regular JS
  * they can be given a representation that loses information that would be needed for ordinary JS

### The `boolish` type

The `boolish` type elides the difference between what would ordinarily be JavaScript booleans and JavaScript numbers. Because these values are only observed in conditionals, their behavior is consistent with JavaScript (0 is treated as false, everything else as true). But we can implement them uniformly as integers internally, regardless of which JS type they actually represent. As a result they cannot be allowed to escape, because they have lost the information of which JS type they really are.

### The `bits64` type

This type represents 64-bit integers. Because there's not really any such thing in JS, it's not exposed. Technically I think we could allow it to escape, but that would just require us to expose the representation as a two-element array. Which is fine, but just gross. And in the future we might like to change the representation in case something like [value objects](http://wiki.ecmascript.org/doku.php?id=strawman:value_objects) comes to pass in JavaScript (see also [bug 749786](https://bugzilla.mozilla.org/show_bug.cgi?id=749786)).

Note that the `bits64` type is not `boolish`, because that would be inconsistent with the JavaScript semantics: it's represented as an array, which is always truthy, even if its integer value is 0.