
1. Custom data type

   In OCaml, the C FFI allows user to  define a custom data type and customize `caml_compare`, `caml_hash` behavior, etc.   This is not available in our backend (since we have no C FFI)

2. Physical (in)equality

   In general, you should only use physical equality as an optimization technique, but not rely on its correctness, since 
it is hardly coupled with the runtime

3. String char range
  
   Currently, bucklescript assumes that char ranges is `0-255`, user should be careful when they pass js string to ocaml side. Note that we are working on a solution for this problem

4. Weak map
   
   OCaml's weak map is not available in bucklescript

