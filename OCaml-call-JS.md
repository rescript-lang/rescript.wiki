
## FFI to js functions

This part is similar to [traditional FFI](http://caml.inria.fr/pub/docs/manual-ocaml-4.02/intfc.html), 
syntax is described as below:

```ocaml
external value-name :  typexpr =  external-declaration  attributes
external-declaration :=	 string-literal  
```

Users need declare types of the foreign function (JS function here) and 
gives it a type and customized attributes

### attributes

* `bs.call`

  example 

  ```ocaml
  external imul : int -> int -> int = "Math.imul" [@@bs.call]
  ```
  Note that if you want to make a single ffi for both c functions and js functions, you can 
  give js foreign function different name

  ```ocaml
  external imul : int -> int -> int = "c_imul" [@@bs.call "Math.imul"]
  ```

* `bs.new`

  This attribute is to help user create a js object
  example:

  ```ocaml
  external create_date : unit -> t = "Date" [@@bs.new]
  ```
* `bs.send`
  
  This attribute is to help user send a message to js object

  ```ocaml
  external getById : dom -> string -> id = "getElementById" [@@bs.send]
  ```
  
  The object is always the first argument and arguments follow.

  ```ocaml
  getElementById dom "xx"
  ```
  will be compiled as 

  ```js
  dom.getElementById("xx")
  ```
* `bs.get`, `bs.set`
  This attribute help get and set the property of an js object.

  ```ocaml
  type textarea
  external set_name : textarea -> string -> unit = "name" [@@bs.set]
  external get_name : textarea -> string = "name" [@@bs.get]
  ```
* `bs.set_index` `bs.get_index`

  This attribute help dynamic access js property

  ```ocaml
  module Int32Array = struct
    type t
    external create : int -> t = "Int32Array" [@@bs.new]
    external get : t -> int -> int = "" [@@bs.get_index]
    external set : t -> int -> int -> unit = "" [@@bs.set_index]
  end
  ```

* `bs.obj`

  This attribute helps create js object literal

  A simple example:

  ```ocaml
  external make_config : hi:int -> lo:int -> unit -> t [@@bs.obj]
  let v = make_config ~hi:2 ~lo:3
  ```
  will be compiled as 

  ```js
  let v = { hi:2, lo:3}
  ```
  You can use optional as well

  ```ocaml
  external make_config : hi:int -> ?lo:int -> unit -> t = "" [@@bs.obj]
  let u = make_config ~hi:3 ()
  let v = make_config ~hi:3 ~lo:2 ()
  ```

  will generate

  ```js
  let u = {hi : 3}
  let v = {hi : 3 , lo: 2}
  ```

* `bs.value` 

   Bind to a js value

   ``` ocaml
   external v : int = "js_values" [@@bs.val]
  ```

* `bs.module`

   Qualify the js value by a module name

   ```ocaml
   external add : int -> int -> int = "add" [@@bs.call] [@@bs.module "x"]
   let f = add 3 4
   ```
   will be compiled as 

   ```ocaml
   var X = require("x")
   var f = X.add(3,4)
   ```

   ```ocaml
   external add : int -> int -> int = "add" [@@bs.call] [@@bs.module "x" "U"]
   let f = add 3 4
   ```

   will be compiled as

   ```ocaml
   var U = require("x")
   var f = U.add(3,4)
   ```


## A simple example: binding to mocha unit test library

   If we want to provide bindings to the [mochajs](https://mochabs.org/) unittest framework, 
   below is an example

   ```ocaml
   external describe : string -> (unit -> unit) -> unit = "describe" [@@bs.call]
   external it : string -> (unit -> unit) -> unit = "it" [@@bs.call "it"]
   ```

   Since, `mochajs` is a test framework, we also need some assertion
   test, we can also describe the bindings to `assert.deepEqual` from
   nodejs `assert` library:

   ```ocaml
   external eq : 'a -> 'a -> unit = "deepEqual" 
    [@@bs.call]
    [@@bs.module "assert"]
   ```

On top of this we can write normal ocaml functions, for example:

   ```ocaml
   let assert_equal = eq
   let from_suites name suite  = 
       describe name (fun _ -> 
         List.iter (fun (name, code) -> it name code) suite)
   ```

   The compiler would generate code as below:

   ```ocaml
   var Assert = require("assert");
   var List = require("../stdlib/list");

   function assert_equal(prim, prim$1) {
     return Assert.deepEqual(prim, prim$1);
   }

   function from_suites(name, suite) {
      return describe(name, function () {
              return List.iter(function (param) {
                          return it(param[0], param[1]);
                        }, suite);
            });
    }

   ```



## FFI to objects *experimental*

Note we will support using OCaml style's objects for FFI in the next release
