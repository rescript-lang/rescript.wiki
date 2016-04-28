[js_of_ocaml](https://github.com/ocsigen/js_of_ocaml) is a compiler which compiles OCaml's bytecode into Javascript, it has been developed for several years and ready for production while Bucklescript is still a very young project (but moving very fast!).

The following [issue](https://github.com/ocsigen/js_of_ocaml/issues/338) on the `js_of_ocaml` github explains one of the original motivation for the BuckleScript project.

The major advantage of `js_of_ocaml` is that it is non intrusive; you can reuse your existing project setup (build system) and simply convert the bytecode output to JavaScript output as a postprocess step. With BuckleScript, users have to adapt their build system for existing OCaml code base.

If you have some OCaml code and happen to want it runnable inside the browser, then `js_of_ocaml` is most likely the option you want, however, if you you target JavaScript (browser/Node.Js) as the primary backend for your application and care about the integration with the JavaScript environment then we believe BuckleScript can offer a better experience. 

We think both projects can help and learn from each other.

## Debuggable output

Bucklescript has a debuggable output. The generated code is pretty close to what would be an hand written JavaScript if you use language features which are also available in JavaScript. Generated code readability is one of the major goal of BuckleScript.

On our roadmap we plan to introduce a debug mode, which will instrument better the OCaml values (combined with chrome formatter tools) so that user can just debug the generated JavaScript easily.

We found it hard to debug `js_of_ocaml` output without sourcemap and even with sourcemap the `symbol names` are gone.

## Separate and faster compilation, potential hot module reloading support

Bucklescript compiles one OCaml module into one Javascript module, it does much less work than `js_of_ocaml`. 

`js_of_ocaml` first compiles and link to low level byte code and then compiles it back to Javascript, which means some unnecessary redundant work. When the user change one file, he has to compile the whole program into a monolithic bytecode first and re-run `js_of_ocaml` to get JavaScript output. `js_of_ocaml` itself runs pretty fast, however, such compilation model means it is pretty hard to get a fast feed back loop. 

## Runtime representations && FFI

Bucklescript tries to stay close to javascript, for example, Buckelescript's array is Javascript's array, while js_of_ocaml introduces one field difference. Bucklescript uses simple attributes to support FFI while js_of_ocaml introduces a fairly sophisticated syntax extension.

Because of BuckleScript own FFI, the runtime libraries are mostly written in OCaml which improves maintenance and optimization opportunities.

## Easy to share OCaml code with JS developers and better integration with NPM

Since BuckleScript generated JavaScript code respect OCaml's `.mli` file, it would be straightforward to share OCaml generated code with other JS programmers.

Bucklescript compiler is aware of NPM module paths and it encourages people to create libraries instead of Js_of_ocaml's executable mode, it is seamlessly integrated into NPM ecosystem.

Note that though bucklescript currently does not support whole-program-compilation mode, user can still use
Closure compiler to do this, the needed meta-data is stored, whole-program-compilation support is on our 
roadmap.

## Performance

We did not do exhaustive benchmarks currently, our initial results shows they are similar (using Google Closure Simple mode for BuckleScript). We will focus on better optimizations later.
