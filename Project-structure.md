### The Henceforth source consists of the following files:
* `Definition` provides the abstract interface that all word definitions must follow
* `Core` contains all implemented interpretable word definitions and a dictionary mapping them to words
* `CompilerDefinitions` contains all implemented word definitions that are used by the compiler
* `Compiler` and `Interpreter` are home to the actual compiler/interpreter implementations
* `Tokenizer` provides a simple class used for parsing input
* `Exceptions` defines a list of exceptions used by this program
* `examples.fth` contains some simple programs showcasing the usage of Henceforth

### To implement a new interpretable definition, you must:
* Add a corresponding child of `Definition` into `Core`
* Add its word mapping into `GetCoreDict()`

### To implement a new compile-only definition, you must:
* Add a corresponding child of `Definition` or `Branching` into `CompilerDefinitions`
* Add a case for it in `AddCompileWord()` and potentially implement its own compile method in `Compiler`