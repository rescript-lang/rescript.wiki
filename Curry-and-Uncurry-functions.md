Note JS functions are all [uncurried](https://en.wikipedia.org/wiki/Currying), while OCaml functions are curried by default
(semantics point of view), in JS runtime, there is non-trivial cost of curry every function, so bucklescript will try its best to uncurry its function in both definition and call site, this will improve its performance and also generate more readable code.

However, since bucklescript can not see the definition of external JS source code, we introduce a special function type `Fn.t` for correct FFI between OCaml and JS functions.

basically, `'a0 -> 'a1 -> .. 'aN` (curried version) is equivalent to `('a0 * 'a1 * .. 'aN) Fn.t` (uncurried version in JS)

```ocaml
(** in module Fn *)
val mkN : 'a0 -> 'a1 -> .. 'aN = ('a0 * 'a1 * .. 'aN) Fn.t
val runN : ('a0 * 'a1 * .. 'aN) Fn.t -> 'a0 -> 'a1 -> .. -> 'aN
```
