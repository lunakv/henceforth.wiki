## Input interpretation
User input is supplied through the standard input and is processed by the interpreter as follows:
1. The `Tokenizer` provides a whitespace separated word token to the interpreter (or a "\n" token indicating end of line).
2.
    1. If the token consists solely of a single backslash, anything after it is considered a comment and the rest of the line is skipped.
    2. If the token consists solely of a single colon, enter the compilation environment (see TODO: add reference).
    3. Otherwise, try to execute the token.
3. Continue the above with another token until the end of line is reached
4. If processing any command on the line produced an exception, print an appropriate error message and skip the rest of the line. Otherwise, print a confirmation message.
5. Continue parsing on the next line.

## Compilation
Input in the compilation environment is handled by the `Compiler` class. It begins when a ":" token is encountered and ends with the ";" token. Compilation is invoked via the `AddDefinition` method and, if successful, results in adding a new `CustomDefinition` instance to the provided dictionary.

### The control-flow stack
Some words (such as IF or REPEAT) may wish to alter the point of continuation in the definition. The location of this continuation is often not known at the time this word is encountered. For example, an IF doesn't know where to jump to until a corresponding ELSE/THEN is found. 

In order to solve this issue, the _control-flow stack_ is used by the compiler. Whenever a word requires a location based on a yet unknown value, the compiler puts its position on the control-flow stack. Then, when the word resolving that location is encountered, we pop the original position from the stack and resolve the word at that position using its `Compile` function. 

This implementation requires proper nesting of all such code blocks. At this time, the values on the control-flow stack aren't checked for correctness, and the user is responsible for correctly specifying all their definitions. Overlapping blocks such as `IF ... BEGIN ... THEN ... REPEAT` are an ambiguous condition.

To at least ensure all jump positions are resolved with some value, the control-flow stack is checked at the end of every compile environment. If it isn't empty, a `BadDefinition` exception is thrown and the new definition is discarded.

### DO loops and LEAVE compilation
Resolving the (+)LOOP word in a definition is special, since it doesn't only need to resolve its jump point to the corresponding DO, but also resolve jumps of all corresponding LEAVE words. To find these, we utilize a _loop-sys_ structure on the control stack.

Whenever we compile a DO statement, a _loop-sys_ is created. _Loop-sys_ begins with the DO's address. Above that is a -1 (since -1 cannot be a definition address). Above these are (if available) addresses of all LEAVE words corresponding to this loop. Finally, on top is another -1.

Then, whenever we compile a LEAVE statement, we find the nearest _loop-sys_ on the stack and append its position below the upper -1. The reason we need this structure and cannot simply push the address on top is that the LEAVE could be inside another code block (eg. `IF ... ELSE`). Pushing the LEAVE's address on top could therefore invalidate the whole stack.

Finally, when (+)LOOP is encountered, the _loop-sys_ should be the top item on the stack, so we remove the top -1, resolve all LEAVEs using the addresses we find, then finally remove the bottom -1 and resolve the (+)LOOP itself using the DO's address below.

### New word compilation
When the compilation environment is entered, the compiler first gets a token representing the new word name. Then, it gets tokens from the input until it reaches ";" and for each of these tokens does one of the following:
- If the token is defined in the dictionary (or is a numeric constant), it is appended to the new definition.
- If the token represents a compile-only word, its compile time semantics are executed by the `AddCompileWord` function.
- Else, an `UnknownWord` exception is thrown and the compilation environment is exited. 

When the compilation environment ends, if the compilation is successful, the new definition is placed in the dictionary mapped to the parsed name.



 


