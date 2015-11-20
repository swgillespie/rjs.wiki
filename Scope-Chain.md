In rjs, SpiderMonkey, and probably other ECMAScript implementations, the **scope chain** is a chain of symbol
tables maintained by the runtime that helps evaluate "symbol expressions" that would otherwise result in an environment lookup (such as identifier expressions). ECMAScript is a little unusual in that it allows for *dynamic  lexical scoping* through the use of the `with` statement and the `eval` function, which makes reasoning about variables at compile-time difficult.

## Motivation
ECMAScript, like any modern programming languages has lexical scopes that affect the resolution of identifiers in a running program. For example, given a ECMAScript program such as this:

```js
var global_var = 42;
function global_function(arg) {
  var local_var = 99;
  return arg + local_var + global_var;
}
```

There are two environments at play here. The first is the **global environment**, which is the outermost environment and contains things that have global scope. In this case, the global environment contains bindings for `global_var`, a variable, and `global_function`, a function. The second environment is a **function environment** whose parent environment is the global environment. The function environment contains bindings for `arg`, an argument, and `local_var`, a variable. 

This scoping scheme is fairly straightforward and is very similar to that of other languages. In theory, then, we should be able to eliminate the names of the identifiers, since it's not the names of the identifiers that are not important - it's their locations of memory to which we are referring. We could then transform our program into a pseudo-ES intermediate form that looks something like this:

```js
var (global 0) = 42;
function (global 1)((argument 0)) {
  var (local 0) = 99;
  return (argument 0) + (local 0) + (global 0);
}
```

In this scheme, we could assign *slots* to every scope, and very efficiently do numeric indexes into these slots instead of having to do a string lookup into a symbol table. In general, this is much more efficient than name-based lookups, and there are many other efficient interpreters that do this very strategy.

However, suppose I had the following ECMAScript program:
```js
var global_var = 42;
function with_function(arg) {
  var local_var = 99;
  with (arg) {
    return global_var + local_var;
  }
}
```

The `with` statement here lifts all properties of the object `arg` into the lexical environment. If `arg` has
a property `x`, then the identifier `x` within the `with` statement will be bound to that property, so that
assignments to it affect the object `arg` and references to it also go through `arg`.

So, suppose I call `with_function` with the object `{}`:

```js
var result = with_function({});
console.log(result); // => 141
```

This is as expected: `global_var` resolves to `42`, `local_var` resolves to `99` and `42 + 99 = 141`. However,
if I call `with_function` with `{ local_var: "a string" }`:

```js
var result = with_function({ local_var: "a string" });
console.log(result); // => "42a string"
```

Or, even worse:

```js
var result = with_function({ global_var: "hello, ", local_var: "world!" });
console.log(result); // "hello, world!"
```

The `with` statement brings with it **dynamic scoping** to ECMAScript - the identifiers that are valid within a `with` statement are entirely dependent on the object that was given to `with`, which is not known at compile-time. Therefore, the runtime must resort to name lookups in order to determine which variable is being referred to from within a `with` statement. If an identifier is encountered within a `with` statement, the runtime must first check whether or not a property with that name exists on the object that was used to enter the `with` statement and, if no such property exists, only then does it consult the function's lexical scope to determine the binding of the variable.

This poses a problem for us, as interpreter writers, as we cannot rely on being able to reduce variable references into slot references at compile-time. Because of `with`, we have to<sup id="a1">[1](#f1)</sup> keep around *symbol tables*, the mappings of string identifiers to their values, as a matter of correctness instead of just performance.

`with` is not the only thing that poses a problem - `eval` also has the ability to change the local lexical scope. Consider a program such as this:

```js
var global_var = 42;
function eval_function(str) {
  var local_var = 99;
  eval(str);
  return local_var + global_var;
}
```

Here, depending on the string parameter, the environment can be altered:

```js
eval_function() // => 141
eval_function("var local_var = -200"); // => -158
eval_function("var local_var = 'i am a computer'"); // => "i am a computer42"
```

## Scope Chains
TODO

## Implementation
TODO

## Footnotes
<b id="f1">1</b> We do not *actually* have to keep around symbol tables in all cases. If we can prove at compile-time that `with` or `eval` statements will not be in play, we can avoid the use of symbol tables and use slot-based addressing that was described above. SpiderMonkey performs this optimization - creating symbol chains is a performance drain and SpiderMonkey tries very hard to avoid it if at all possible. [↩](#a1)
