
Disclaimer: This post is opinionated, please take it with a grain of
salt and make your own judgement call.

**Work in progress -- not finished yet**

Bucklescript is designed for large scale programming under Javascript
platform.

Its goal is not just running OCaml programs under Javascript
platform, it tries to bring all Javascript developer tools to OCaml
ecosystem, while brings  type safety and exprssivity of OCaml
languages to the mass of Javascript developers.

If you are interested in compilation time that existing Javascript
transpilers(babel, buble or traceur) cost or projects like
[typescript](https://www.typescriptlang.org/),
[Elm](http://elm-lang.org/), [Purescript](http://www.purescript.org/)
or , you will probably be interested in bucklescript.


Bucklescript is not a new language, it reuses the existing OCaml
programming language while still deliver debuggable/performant 
Javascript code.

In a short, buckescript compiles **much faster** than existing
transpilers, generate **more efficient code** while keep its Javascript
output **readable**.

When in production mode, bucklescript will do agressive dead code
elimination in module level and reuse Google Closure Compiler for link
level, unlike most transpiled languages, it generates **much less
code** than handwritten Javascript, you don't need to split your
libraries into small pieces like what lodash did, that's the compiler
and linker's job.


# Too good to be true, or how can it be possible?

1. OCaml is very close to  Javascript. 

   Take purescript for example, it's mostly Haskell with strict
   semantics, while OCaml itself is a strict functional language by
   default, OCaml is not just a functional language, its name --
   Objective Caml-- means OCaml supports Object oriented programming
   in first class, more importantly, OCaml's OO style is **structual
   typing** and it also has built in support for **row polymorphism**,
   which means OCaml's type system is a natural fit for Javascript
   programs.
   
   OCaml does not have an opinionated type system, it encourages
   functional programming in general, however, it supports
   straightforward imperative programming or object oriented
   programming when you really need it. As a practial programmer, I
   find this really helps, we do functional programming in general,
   however, there are some cases that imperative style makes sense.

2. Bucklescript reuses OCaml existing ecosystem

   OCaml compilers are famous for blazing fast compile time, and as a
   programmer, I think compile time really matters if not one of the
   important issues for a compiled language.

    [[images/compile-time.png]]
    
   Above is a picture about how OCaml compiles fast compared with
   other languages (S for Scala, K for Koltin)
   
   Bucklescript reuses most of the OCaml compiler (parsing/type
   checking and pattern match compilation), its type checker
   [was well engineered](http://okmij.org/ftp/ML/generalization.html)
   to run fast.

   Before OcamlScript, there was an existing
   [OCaml to JS compiler](Difference-from-js_of_ocaml), bucklescript
   stands on the shoulders of gaints, for example, from day one,
   bucklescript has an assmebly backend for best performance, develop
   environment and
   [Js backend](http://bloomberg.github.io/bucklescript/js-demo/) for
   its reach. While none of them (Elm, Purescript, typescript) has
   support both ASM backend and JS backend.

3. Bucklescript is an optimizing compiler and will do more in the future.

   Since OCaml has a sound type sytem, and functional languages are
   generally easier to optimize, unlike typescript, we did lots of
   optimizations for efficient Js output.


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

In buckle such instantialization happens in compile time instead of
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
propogation are also introduced.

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




