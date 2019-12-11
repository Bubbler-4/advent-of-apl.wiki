## Programming

### String manipulation: `dfns.words` and `dfns.segs`

We could use PCRE regex to process string inputs, but it's pretty heavy. In the context of AoC, we can get away with `dfns.words` or `dfns.segs` in most cases.

* `dfns.words`: given a specification of words, returns the string chunked into words and non-words.
* `dfns.segs`: given a list of non-word chars, returns the string chunked into words (non-words are discarded).

## Performance

### `dfns.cmpx expr1 expr2 .. exprn`

Compare running times of expressions given as strings. An asterisk is marked on the left if that expression's result doesn't match that of the first one.

### `]PERFORMANCE.profile summary -expr=(expr) -lines`

Gives how much time was spent for each line of code. Works with (nested) multi-line dfns.

### General tips

* Use special-cased expressions when appropriate.
* Modified assignment with non-primitive function is much slower than that of primitives.
* Boolean arrays are faster than general number arrays.
* Use Hash Array `1500⌶` for growing sets and dictionary keys. Note that deleting arbitrary element is slow.
