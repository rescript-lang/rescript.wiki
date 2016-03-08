
1. Custom data type

   In OCaml, the C FFI allows user to  define a custom data type and customize `caml_compare`, `caml_hash` behavior, etc.   This is not available in our backend (since we have no C FFI)