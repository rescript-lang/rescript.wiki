Disclaimer: This post is opinionated, please take it with a grain of
salt and make your own judgement call.

**Work in progress -- not finished yet**

Bucklescript is designed for large scale programming under Javascript
platform.

Its goal is not just running OCaml programs under Javascript
platform, it tries to bring all Javascript developer tools to OCaml
ecosystem, while brings  type safety and expressiveness of OCaml
languages to the mass of Javascript developers.

If you are interested in compilation time that existing Javascript
transpilers(babel, buble or traceur) cost or projects like
[typescript](https://www.typescriptlang.org/),
[Elm](http://elm-lang.org/), [Purescript](http://www.purescript.org/)
or , you will probably be interested in bucklescript.


Bucklescript is not a new language, it reuses the existing [OCaml
programming language](https://ocaml.org/) while still deliver debuggable/performant 
Javascript code.

In a short, buckescript compiles **much faster** than existing
transpilers, generate **more efficient code** while keep its Javascript
output **readable**.

When in production mode, bucklescript will do aggressive dead code
elimination in module level, it is more than tree shaking, it will 
analyze the program to do purity analysis, on the linker level, it currently 
reuse [Google Closure Compiler](https://developers.google.com/closure/compiler/).

Unlike most transpiled languages, it generates **much less
code** than handwritten Javascript, you don't need to split your
libraries into small pieces like what [lodash](https://github.com/lodash/lodash) did, 
that's the compiler and linker's job.


# Too good to be true, or how can it be possible?

1. OCaml is REALLY CLOSE to  Javascript after type erase. 

   Take [purescript](http://www.purescript.org/) which is designed to 
   generate readable Javascript for example, 
   it's mostly [Haskell](https://www.haskell.org/) with strict evaluation semantics.
   While in OCaml we don't need invent a new language since it is already strict by default.

   Moreover, the lengthy name -- Objective Caml,  
   means OCaml provides built in support for Object Oriented programming
   OCaml's  [structual typing](https://en.wikipedia.org/wiki/Structural_type_system) and
   row polymorphism captures the flexibility of 
   Javascript programs very well -- structural typing is a formal way of duck typing.
   
   OCaml does not have an opinionated way of effects, it encourages
   functional programming in general, however, it supports
   straightforward imperative programming or Object Oriented
   programming when you really need it. As a practical daily programmer, I
   find this is a big deal, we do functional programming in general,
   however, there are some cases that imperative style makes perfect sense.

2. Bucklescript on top of OCaml ecosystem

   OCaml compilers are famous for blazing fast compile time, and as a
   programmer, I think compile time really matters if it is not the most
   important issues for a compiled language.

    [[images/compile-time.png]]
    
   Above is a picture about how OCaml compiles fast compared with
   other languages (S for Scala, K for Koltin, TS for TypeScript)
   
   Bucklescript reuses most of the OCaml compiler (parsing/type
   checking and pattern match compilation), its type checker
   [was well engineered](http://okmij.org/ftp/ML/generalization.html)
   and written in an imperative style to make it fast.

   Before BuckleScript, there is an existing
   [OCaml to JS compiler](Difference-from-js_of_ocaml), bucklescript
   stands on the shoulders of such excellent tools, for example, from day one,
   bucklescript has an assembly backend for best performance used in  develop
   environment and
   [Js backend](http://bloomberg.github.io/bucklescript/js-demo/) to
   deliver to more people without installation. 

   While none of them (Elm, Purescript, or typescript) has
   support of both ASM backend and JS backend.

3. Bucklescript is an optimizing compiler and will do more in the future.

   Since OCaml has a sound type system, and functional languages are
   generally easier to optimize, unlike typescript, we did lots of
   optimizations for efficient Javascript output.


# A naive example to walk through


```OCaml
let test () =
  let m = ref IntMap.empty in
  let count = 1000000 in
  for i = 0 to count do
    m := IntMap.add i i !m
  done;
  for i = 0 to count  do
    ignore (IntMap.find i !m)
  done

let () = test()
```


Its output code is as below

```js
function test() {
  var m = /* Empty */0;
  for(var i = 0; i<= 1000000; ++i){
    m = add(i, i, m);
  }
  for(var i$1 = 0; i$1<= 1000000; ++i$1){
    find(i$1, m);
  }
  return /* () */0;
}

test(/* () */0);

```

We rewrite it using Facebook's
[immutable](http://facebook.github.io/immutable-js/) library

```js
'use strict';
var Immutable = require('immutable');
var Map = Immutable.Map;
var m = new Map();
var test = function() {
  var count = 1000000;
  for(var i = 0; i < count; ++i) {
    m = m.set(i, i);
   }
  for(var j = 0; j < count; ++j) {
    m.get(j);
    }
}

test();
```


Runtime performance:

- BuckleScript Immutable Map: 1186ms
- Facebook Immutable Map: 3415ms

Code Size:

- BuckleScript (Prod mode): 899 Bytes
- Facebook Immutable: 55.3K Bytes

## Why it is faster than handwritten tweaked JS code?

It's hard to explain JS performances in general, however, we will 
explain some optimizations we did. For example, in OCaml, `Map`
is like C++ templates, it will be instantiated by a comparison
function, like below:

```ocaml
module IntMap = Map.Make(struct
  type t = int
  let compare (x : int) y = compare x y
  end
)
```

In buckle such instantiation happens in compile time instead of
runtime.

Data representations are also optimized

```OCaml
(** Map.t *)
type 'a t =
  | Empty
  | Node of 'a t * key * 'a * 'a t * int
```

Since there are only two branches in the
[algebraic data type](https://en.wikipedia.org/wiki/Algebraic_data_type),
`Empty` will be simply encoded as `0 /* Empty */` (with comments for readable
output) and `Node(l, x, data, r, height) ` will be encoded as
`/*Node*/ [l,x,data,r,height]`

Other optimizations like tail call conversion, inline and constant
propagation are also introduced.

## Why it generates such smaller code?

We do two levels of dead code elimination, in the module level,
bucklescript will try to find dead code and remove unused values, on
the link level, bucklescript can make use of Google Closure Compiler
to do the global analysis.

Even bucklescript runtime is written in OCaml itself, this means such
runtime can also benefit from dead code elimination.

There are other factors count, mostly code organized in functional
style are much easier to do the tree shaking while harder to remove
for OO style, OCaml's standard library and runtime are organized in an
independent style, which also helps dead code removal.




