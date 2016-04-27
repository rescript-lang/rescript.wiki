
**BuckleScript Basics**

* [[FAQ]]

* [About OCaml](https://ocaml.org/)

* [[Compiler options]]

* [[How to adapt your build system]]

* [[Extensions to OCaml Language]]

* [[Semantics difference from other backends]]


# Why JavaScript Platform

JavaScript is not just the *only* language in the browser, but also
the *only* cross platform language in town, it is truly
everywhere: users don't need to install binaries to access software, a link will work.

Another important factor is that the Javascript VM is already quite fast and keeps on getting faster. 
JavaScript platform is therefore more and more capable of supporting large applications.

# Why BuckleScript

BuckleScript is mainly designed to solve the problem of large scale JavaScript programming:

1. Industrial strength type system with type inference (No verbose type annotation required). This is
thanks to OCaml's type system.

2. Dead code elimination at all levels (function, module, global)

3. Offline optimizations. JavaScript is a dynamic language, it takes
   time for the VM to optimize it at runtime, it's better to optimize it at
   compile time if we can.

At the same time we try to avoid the cost of compilation as much as we can:

1. Very fast compilation
   OCaml bytecode compilation is known to be fast (one or two order faster
   than other similar langauges: [Scala](http://www.scala-lang.org/)
   or [Haskell](https://www.haskell.org/)), BuckleScript shares the same
   property.

2. No name mangling, the generated JavaScript code is human readable.

3. Separate compilation. We map one OCaml module into one JS module.

# Resources for Learning OCaml

The offical [ocaml](https://ocaml.org/) website has a comprehensive
list of tutorials about 
