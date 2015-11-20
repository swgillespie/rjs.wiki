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
The **scope chain** is a linked list of **scopes** whose first element is always the **global scope**.
Whenever an identifier is referenced through any of the name bytecode commands, it consults the scope chain.

Each scope is one of three kinds:
* The *global scope*, a special scope with no parent,
* A *function scope*, a scope introduced by a function,
* A *with scope*, a scope introduced by closing over an object and projecting its properties
  into the current lexical scope.

Each kind offers the following abstract methods, in line with the spec section 10.2.1: Environment Records:
* `has_binding(identifier: ident) -> bool` - Whether or not a binding exists for the given identifier,
* `create_mutable_binding(identifier: ident, can_be_deleted: bool)` - Creates a mutable binding in a scope
   with the given name and whether or not that record can be deleted.
* `set_mutable_binding(identifier: ident,  value: value, strict: bool)` - Sets a mutable binding in a scope
   with the given name and value, with the given strictness semantics.
* `get_binding_value(identifier: ident, strict: bool)` - Gets a binding value from the scope, with the given
   strictness semantics.
* `delete_binding(identifier: ident) -> bool` - Deletes a binding from the scope, returning `true` if the
   deletion was successful, and `false` if it was not.
* `implicit_this_value() -> value` - Returns the `this` value on calls to function objects that are obtained
   from this scope.

Each one of these operations is invoked while interpreting bytecode ops, which may call these operations under
the hood.

## Implementation
In rjs, each scope in the scope chain is allocated and managed by the garbage collector. The reason for this is that it is possible for closures to live longer than the scope chain that spawned them, and closures can reference their environment - so a closure needs to be able to keep its scope chain alive throughout the duration of its lifetime.

Every scope except for the global scope maintains a pointer to its parent scope, which is traced by the collector. This has the side effect of a closure holding *all* of the variables in its scope chain live, not
just the ones that it explicitly captures<sup id="a2">[2](#f2)</sup>.

Since a closure *implicitly* captures everything in the scope chain, not just ones it explicitly references,
it requires that *all variables* be allocated on the heap to preserve reference semantics of captured variables.
This is not desirable, as it increases GC pressure and greatly slows down primitive operations that ideally
would operate on unboxed values.

I anticipate that this will be a source of performance problems for rjs. Ideally, once rjs reaches a stage where
it can run programs correctly, it would be great to adopt some of the strategies that SpiderMonkey does to optimize scope chains and local variables. There are a couple things that could be done:
* A more intelligent closure system that keeps live only variables that have been explicitly closed over,
* An escape analysis system that can identify whether a variable is closed over and, if it is not, leave it
  unboxed (especially important for arithmetic)
* Extra performance optimizations that kick in during strict mode, where `with` statements are prohibited and
  `eval` is slightly restricted

Ideally, I think that the compiler should be able to drop into a slot-addressing mode as described in this document wherever it is permitted to - i.e. whenever it can identify no uses of `eval` or `with`.


## Footnotes
<b id="f1">1</b> We do not *actually* have to keep around symbol tables in all cases. If we can prove at compile-time that `with` or `eval` statements will not be in play, we can avoid the use of symbol tables and use slot-based addressing that was described above. SpiderMonkey performs this optimization - creating symbol chains is a performance drain and SpiderMonkey tries very hard to avoid it if at all possible. [↩](#a1)


<b id="f2">2</b> SpiderMonkey used to have the idea of a *null closure*, a function that does not capture its environment. For those functions, the scope chain link can be omitted since it's known at compile-time that that function cannot reference anything outside its own scope. [↩](#a2)
