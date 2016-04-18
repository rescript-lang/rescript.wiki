
Disclaimer: This post is opinionated, please take it with a grain of salt.

Bucklescript is designed for large scale programming in Javascript
platform.

If you are interested in projects like [Elm](http://elm-lang.org/),
[Purescript](http://www.purescript.org/) or
[typescript](https://www.typescriptlang.org/), you will probably be
interested in bucklescript.

Compared with those new languages designed just for Javascript,
bucklescript is not a new language, it reuses the existing OCaml
programming language while still deliver debuggable/performant
Javascript code.

In a short, buckescript compiles **much faster** than existing
transpilers, generate **more efficient code** while keep its Javascript
output **readable**.


# How can it be possible?

1. OCaml is like a formal view of Javascript. 

   Take purescript for example, it's mostly Haskell with strict
   semantics, while OCaml itself is a strict functional language by
   default, OCaml is not just a functional language, Objective Caml
   means OCaml supports Object oriented programming in first class,
   more importantly, OCaml's OO style is structual typing and it also
   has built in support for row polymorphism, which means Ocaml's type
   system is a natural fit for Javascript programs.
   
   OCaml does not have an opinionated type system, it encourages
   functional programming in general, however, it supports
   straightforward imperative programming or object oriented
   programming when you really need it.

2. Bucklescript reuses OCaml eco-system

   OCaml compilers are famous for blazing fast compile time, and as a
   programmer, I think compile time really matters if not one of the
   important issues for a compiled language.

    ![]([[https://github.com/bloomberg/bucklescript.wiki/blob/master/compile-time.png|alt=octocat]])

3. Bucklescript is an optimizing compiler


