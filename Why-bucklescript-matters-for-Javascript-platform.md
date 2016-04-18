
Disclaimer: This post is opinionated, please take it with a grain of
salt and make your own judgement call.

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
module IntMap = Map.Make(struct
  type t = int
  let compare (x : int) y = x - y
end)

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




