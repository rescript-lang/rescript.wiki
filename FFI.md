Note that the doc currently does not reflect the actual implementation, 
it is subject to change but it serves as a guide and we will 
follow the design princple described here.



# Runtime Representation

Below is a description of how ocaml values are encoded in js, 
the *internal* description means user should not rely on its actual
encoding (and it is subject to change), user should expose constructor
function and destruct function instead.

For example, user should not rely on how `list` is encoded in js, instead
it can expose three functions `List.cons`, `List.hd` and `List.tl` and js
code can only rely on such three functions.

## int
  - javascript type : number
  
## nativeint
  - javascript type : number

## int32
  - javascript type : number

## int64
  - javascript type : an array of two numbers
   
## float
  - javascript type : number
    
## bool
  - true -> 1 
  - false -> 0
  
## char
  - javascript type : number
  for example, `'a'` is encoded as its ascii code `97`

## string
  - javascript type : string
        
## bytes         
  - javascript type : Number Array 
    (buffer when in NodeJS?)
    
## array         
  - javascript type : Array

## tuple
  - javascript type: Array
  for example, `(a,b)` is encoded as `[a,b]`

## Js.boolean (provided by bucklescript)
  - javascript type: boolean   
  - Js.true_ -> true
  - Js.false_ -> false

## `'a Js.opt` (provided by bucklescript)
  - either `'a` or `null`  
  We provide several functions in `Js` module for constructing and destructing:  
  
  ```ocaml
  val from_opt : 'a opt -> 'a option
  val to_opt : 'a -> 'a opt
  val is_nil : 'a opt -> bool
  ```
  It's more efficient then `'a option` since it is unboxed, when user 
  want to get the value, he can write code as below
  
  ```ocaml
  match Js.from_opt x with
  | Some x -> 
    (* non null branch *)
    begin
    (* ... *) 
    end
  | None ->
    (* null *)
    begin
    (* ... *) 
    end
  ```
  Note that `Js.from_opt` is in general optimized, so that it will 
  not be boxed (converted to `'a option`).

## `'a Js.def` (provided by bucklescript)
  - either `'a'` or `undefined`
    
  We provide several functions in `Js` module for constructing and destructing:  
 
  ```ocaml
  val from_def : 'a def -> 'a option
  val to_def : 'a -> 'a opt
  val is_undef : 'a def -> bool 
  ```  
    
## `'a option` (internal)

## `'a list` (internal)
  
## record (internal)
  
## variant (internal)
## polymorphic variant (internal)
## object (internal)

TODO

# JS Call OCaml

Since ocamlscript guarantees all ocaml functions are exported as it
is, there is not too much work needed.

Some things need be taken care of:

1. `external` exports are not exported as js functions, if you really
   want to export those external functions, please write `val` instead. 

2. `operators` are escaped, since Javascript does not support user
   defined operators, for example instead of calling `Pervasives.(^)`,
   you have to call `Pervasives.$caret` from your Javascript functions
   (TODO: document the conversion rules)


# OCaml Call JS

## FFI to js functions

This part is similar to [traditional FFI](http://caml.inria.fr/pub/docs/manual-ocaml-4.02/intfc.html), 
syntax is described as below:

```ocaml
external value-name :  typexpr =  external-declaration  attributes
external-declaration :=	 string-literal  
```

Users need declare types of the foreign function (JS function here) and 
gives it a type and customized attributes

 
## FFI to objects
