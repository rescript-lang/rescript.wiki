Currently all tests are in `jscomp/test` directory, if you add a new file, 

Step1: add the filename in `jscomp/test/test.mllib`

Step2: add a  suite test

The specification is in `jscomp/test/mt.ml`

for example a simple tests would be like

```ocaml
let suites : _ Mt.pair_suites = Mt.[
  "hey", (fun _ -> Eq(true, 3 > 2));
  "hi", (fun _ ->  Neq(2,3);
  "hello", (fun _ -> Approx(3.0, 3.0));
   "throw", (fun _ -> ThrowAny(fun _ -> raise 3)) 
]
let () = Mt.from_pair_suites __FILE__ suites
```

Step3: run the test

Suppose you have mocha installed, if not, try `npm install mocha`

```
mocha -R list jscomp/test/your_test_file.js
```

Step4: See the coverage


```
npm run cover
```