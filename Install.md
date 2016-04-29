# Build the source compiler

## Using [opam](https://opam.ocaml.org/) package manager

To build BuckleScript, you need build a specific OCaml compiler and then build bucklescript.

If you have `opam` installed, it will be pretty easy:

```sh
opam update
opam switch ocaml-4.02.3+buckle-1
```

## From source
To build OCaml compiler from source, first you need download compiler source [here](https://github.com/bloomberg/ocaml/releases) (version 4.02.3+buckle-1):

You can follow the instructions in the repo, a simple build would be like this below

```sh
cd ocaml
./configure -prefix `pwd` # put your preferred directory
make world.opt
make install
```

The patched compiler is installed locally into your `$(pwd)/bin`
directory; check if `ocamlc.opt` and `ocamlopt.opt` are there, then temporarily
add them into your `$(PATH)` (eg - `PATH=$(pwd)/bin:$PATH`).



  
# Build BuckleScript

Note that assume you already have the right version `ocamlopt.opt` in the PATH
## From source

Download the source from https://github.com/bloomberg/bucklescript/releases

```sh
cd ./jscomp
make world
```

Now you have a binary called `bsc` under `jscomp/bin` directory,
put it in your `PATH`. You could also set an environment variable
pointing to the stdlib, like `BSC_LIB=/path/to/jscomp/stdlib`


Note by default, `bsc` will generate `commonjs` modules, you can
override such behavior by picking up your own module system:


```sh
MODULE_FLAGS='-js-module amdjs' make world
MODULE_FLAGS='-js-module commonjs' make world
MODULE_FLAGS='-js-module goog:buckle' make world
```


## Using NPM

```sh
npm install --save bs-platform
```

See [[how to create a simple example with NPM]]