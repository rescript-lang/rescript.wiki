[js_of_ocaml](https://github.com/ocsigen/js_of_ocaml) is a popular compiler which compiles OCaml's bytecode into Javascript. It is the inspiration for this project, and has already been under development for several years and is ready for production. In comparison, BuckleScript, while moving fast, is still a very young project. BuckleScript's motivation, like `js_of_ocaml`, is to unify the ubiquity of the JavaScript platform and the truly sophisticated type system of OCaml, however, there are some areas where we view things slightly differently from `js_of_ocaml`. We describe below, some of these differences, and also refer readers to some of the original informal [discussions](https://github.com/ocsigen/js_of_ocaml/issues/338).

## Intrusiveness

The major advantage of `js_of_ocaml` is that it is non intrusive; you can reuse your existing project setup (build system) and simply convert the bytecode output to JavaScript output as a post-processing step. 

With BuckleScript, however, users have to adapt their build system for existing OCaml code base. In BuckleScript, we traded intrusiveness for being able to extract more information from the code. 

We think there's a need for both tools to exist simultaneously. If you have some OCaml code, and your primary motivation is that it should run inside a browser, then `js_of_ocaml` is a very good choice. However, if you target JavaScript (browser/Node.Js) as the primary backend for your application and care about the integration with the JavaScript environment then we believe BuckleScript can offer a better experience. We also think both projects can help and learn from each other.

## Debuggable Output

Bucklescript generates debuggable output owing to its focus on backend JavaScript. Moreover, the generated code is pretty close to the JavaScript one might write by hand, especially if you use mostly the language features which are shared between JavaScript and OCaml. Generated code readability is one of the major goals of BuckleScript. 

`js_of_ocaml` however, produces code with mangled names, which is typically not a concern, except when the code is used as a primary backend and must be extensively debugged and maintained. In these situations, `js_of_ocaml` proves difficult to debug. The code produced lacks [source-mapping](https://en.wikipedia.org/wiki/Minification_(programming)#Source_mapping) and even if it had existed, the big drawback is that the original symbol names are lost.

Somewhere down the road, we also plan to introduce a "debug mode", which will better instrument OCaml values (combined with chrome formatter tools), so that the user can debug the generated JavaScript easily.

## Separate Compilation

Bucklescript compiles one OCaml module into one Javascript module separately from others, owing to which it ends up doing less work than `js_of_ocaml`. `js_of_ocaml` first compiles and link to low level byte code and then compiles the output to Javascript. This means some unnecessary work is done - the bytecode is never used.

 Moreover, when a user changes one file, he has to compile the whole program into a monolithic bytecode first and re-run `js_of_ocaml` to get JavaScript output. And while `js_of_ocaml` itself runs pretty fast, however, such compilation model means it is pretty hard to get a fast feedback loop. Again, this is only of concern when your target is JavaScript code, and not just a browser.

With BuckleScript, both the compilation and the developer feedback loop are fast, moreover the separate compilation strategy also opens the door for supporting [hot module replacement](http://webpack.github.io/docs/hot-module-replacement.html) in future.

## Runtime Representations && FFI

For the run-time representation of values, BuckleScript tries to stay close to JavaScript. For example, BuckeleScript's array is the same as JavaScript's array. In contrast, `js_of_ocaml` introduces a difference of one field - this means that in writing Foreign Function Interfaces (FFI), users of `js_of_ocaml` must introduce a new type for an `array`, which can be slightly more cumbersome, than using built-in types, e.g. `val : int array` .

Also, BuckleScript favors using only [attributes](http://caml.inria.fr/pub/docs/manual-ocaml/extn.html#sec245) to support writing an FFI, and as a result it lacks some expressiveness. On the other hand, `js_of_ocaml` introduces a very sophisticated and expressive syntax extension, which works great most of the time, but can sometimes generate confusing compiler errors, and be difficult to integrate with existing IDEs and build systems. But most importantly, because of BuckleScript's own FFI, the runtime libraries are mostly written in OCaml, which improves maintenance and optimization opportunities for us.

## Integration with Existing Ecosystems

OCaml programmers tend to browse and understand codebases using the `.mli` interface. Since `js_of_ocaml` is less intrusive and targets a different use-case, it cares only about the byte-code, and does not respect the `.mli` interface in its JavaScript exports, i.e. looking at a `.mli` file tells the programmer very little about the generated JavaScript. 

In contrast, BuckleScript's generated JavaScript code respects OCaml's `.mli` interface, and therefore, whether communicating with other programmers, the `.mli` can continue to be used as the primary documentation of an API.

BuckleScript is also aware of `npm` module paths and it encourages people to create libraries in contrast with `js_of_ocaml`'s executable mode. It integrates seamlessly into the `npm` ecosystem. Of course, this comes at a cost - BuckleScript currently does not support whole-program-compilation mode. The user can still use a bundler/linker such as the Google Closure compiler to do this, i.e. the needed meta-data is stored. Whole-program-compilation support is very likely to be prioritized in the future for BuckleScript.

## Performance

We have not conducted exhaustive benchmarks yet, however, our initial results show similar performance between `js_of_ocaml` and BuckleScript (using Google Closure simple optimization level). We intend to focus on more performance optimizations in future.