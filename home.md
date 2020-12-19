### PrCxx Can Answer C++ GDB Questions, Such As...
* Is that `vector` iterator still valid after the `vector::resize()` call?
* These four `list`s are all same type; which of them does that iterator point into?
* From `unordered_set::load_factor()` I get the load factor mean; but what's the standard deviation? And, for when mean is too easily skewed, what's the median??
* Did calling `vector::shrink_to_fit()` just now have an effect?
* Would `list` use less heap storage than `deque`, as underlying container of `queue` here?
* Which of these two `optional` wrappers wraps nothing, and which wraps a `nullptr`?
* How many elements does my `forward_list` have now?
* What exactly is the space overhead due to virtual functions, here?
* Just how cache-unfriendly would this `map` be, if traversed by a normal `forward_iterator`?
* Is this `string` using Small Object Optimization now?  How about that `any` wrapper?
* My hash function is expensive; are hashcodes being cached in that `unordered_multiset`?
* What type is GCC talking about, in this error message that takes up half the screen?
* Is `operator=(T&&)` available for the type currently managed by this `variant` wrapper?

### PrCxx Can Satisfy C++ GDB Wishes, Such As...
* I wish to know where the padding in my classes is, without writing a special routine for each class and updating it for every composition or inheritance change.
* I wish for a `whatis` alternative that would report an STL container's allocator, but _only_ when the allocator is custom.
* I wish for a `whatis` alternative that would report type of `string` objects as just "`string`", and not as "`basic_string< char, char_traits<char>, allocator<char>>`" every time.
* I wish for a `ptype` alternative that would descend into all datamembers _except_ STL objects.
* With inheritance hierarchy 20 levels deep, I wish for a `ptype` alternative that would show _just the bases which contributed_ at least one datamember.
* With struct nesting 10 levels deep, I wish for a `ptype` alternative that would show just the fundamental datamembers.
* I wish for a `ptype` alternative that would show me, in one glance and for all datamembers, _which base_ class each datamember came from.
* I wish for a `ptype` alternative that would show each datamember's size and offset, clearly but compactly.
* I wish for a `ptype` alternative that would list just datamembers' _as-declared_ type; or just their _underlying_ type, with all `typedef`s decoded and `using` resolved; or both at once!