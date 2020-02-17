## Stack
Since Forth is a stack-based language, we need access to a stack. In Henceforth, we use the `Stack` class, which is mainly just a wrapper on `std::stack<ptrdiff_t>`. Note this means every stack object is represented as a `ptrdiff_t` value (or a combination thereof). This class has the added benefit of throwing an instance of the `StackUnderflow` exception whenever someone tries to access or pop an item from an empty stack.

While this safeguard is technically not necessary, as the Forth standard defines accessing an empty stack as _an ambiguous condition_, the advantages of proper exception handling were deemed to be worth the performance impacts they incur.

## Definitions
### The Definition interface
The run-time (and sometimes compile-time) semantics of each supported word are represented as a child of the abstract class `Definition`. The interface of Definitions consists of two main member functions.
1. The `Run` function is invoked whenever we want to execute the word's run-time semantics. Each derived class must provide an override for this function.
2. The `Compile` function can serve to provide additional context to a word during compilation that was unavailable during the object's creation (see Branching below). This function is empty by default.

### Definition dictionaries and smart pointers
A `DefDict` instance represents a dictionary mapping words to their compiled definitions. To allow for virtualisation, this map stores pointers to allocated `Definition` objects instead of storing the instances themselves. 
Since we may want to use the same word in multiple user-created definitions (see below), we use shared pointers. Therefore, a `map<string, shared_ptr<Definition>>` is a suitable data structure for our dictionary.


### User-defined words
Forth provides users with means to define and attach semantic meaning to their words of choice. Each so defined word is represented by the `CustomDefinition` class. This class contains a vector of definitions (or rather, pointers to definitions), which are executed in sequence when this definition is invoked. Non-empty custom definitions can only be created by a `Compiler` (see [here](https://github.com/lunakv/henceforth/wiki/Run-time-flow#compilation)). 

Since some words (such as "IF") may want to alter the point of continuation as part of their execution, custom definitions provide a reference to an _instruction pointer_ as the third argument of the `Run` function. This argument is ill-defined when this function is called directly through the interpreter, which is why words that modify it are usually available only in the compilation environment.

Definitions that modify the instruction pointer are often dependent on a yet unknown location of another definition. These definitions should derive from the `Branching` class, which is able to receive the proper location once found through the `Compile` function. For more information on how these locations are found and resolved, see [this page](https://github.com/lunakv/henceforth/wiki/Run-time-flow#compilation).

### Run-time stack arguments
As mentioned above, most words need access to a stack to operate on. In Forth, there are two stacks accessible by the run-time:
1. The _data stack_, sometimes called just _the stack_, is the main stack on which data is saved, manipulated, and retrieved from.
2. The _return stack_ is used for loop control values, run-time nesting information, and - with [certain restrictions](https://forth-standard.org/standard/usage#usage:returnstack) - as temporary value storage for definitions. (Note: the latter two options aren't currently supported by Henceforth).

The data stack and the return stack are created as `Stack` member objects of the interpreter and are provided by reference as the first and second arguments to the `Run` function respectively. 