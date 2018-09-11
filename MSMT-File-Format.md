The musfix smt format uses a lisp-like representation for expressions and other declarations. All expressions therefore use prefix notation. For example, to write the arithmetic expression `1 + 2`, you would write `(+ 1 2)`.

## Expression

An expression can consist of:

* Literals:
  * Booleans: `True`, `False`
  * Integers: `1`, `-27`, `42`, etc.
  * Sets: `{}`, `(Set 1 -27 42)`, `(Set True)`, etc.
  * Maps: `(Map_default 7)`, etc.
* Variables: `v`, `something`, `jack_the_rabbit`, etc.
* Constants: `v'`, `somethingElse`, `patience`, etc.
* Functions:
  * Arithmetic operations: `*`, `+`, `-`
  * Boolean operations: `=`, `!=`, `>`, `>=`, `<`, `<=`, `&&`, `||`, `=>`, `<=>`
  * Set operations: `union`, `intersection`, `diff`
  * Map operations: `member`, `subset`
  * Uninterpreted functions: `length`, `f`, etc.

Expressions are used to define the program logic that you wish to verify, either in Horn Constraints or in Qualifiers.


## Variable

Before a variable can be used in an expression, it must first be declared in the binding of the constraint or qualifier where it is being used.

To declare a variable, use a lower-case or underscore prefixed name followed by a sort

`(name Sort)`

Example:

```lisp
(i Int)
(b Bool)
```

## Sort

There are built-in sort primitives for `Int`, `Bool`, `Map`, and `Set`.

`Map` and `Set` both are constructed sorts that require additional sorts as parameters.

Example:

```lisp
(Map Int Int)
(Set Bool)
```

Additional sorts can be declared with the top-level binding `declare-sort` using an upper-case name and a count specifying the number of additional sort parameters.

`(declare-sort Name count)`

Example:

```lisp
(declare-sort List 1)

... (x (List Int)) ... ; Inside the binding of a constraint/qualifier
```

It is also possible to use polymorphic sorts anywhere that a sort is required by preceding a name with an @. This can also be done with constructed sorts.

`@Name`

Example:

```lisp
; All of these variables can be unified to have the same sort

(declare-sort List 1)

(x (List Int)) ; x is a List of Int

(y (List @0)) ; y is a List of anything

(z (@A @B)) ; z is any constructed sort that takes one sort
```


## Constants

Constants can be used in place of variables. To declare a constant, use a lower-case name followed by a sort.

`(declare-const name Sort)`

Constants can also be declared __distinct__, which ensures that they must be assigned different values

`(assert (distinct names))`

Example:

```lisp
(declare-const one Int)
(declare-const zero Int)

(assert (distinct one zero))
```

## Uninterpreted Functions

Functions are declared with a lower-case name, a list of the sorts of arguments, and a return sort. When called, this function is uninterpreted, but will sort check its return type and arguments.

`(declare-fun name (Argument_Sorts) Return_Sort)`

Example:

```lisp
(declare-fun foo (Int Int) Bool)
(declare-fun bar (Int) Bool)

; Inside of a constraint/qualifier
... (v0 Int) (v1 Int) ... (= (foo v0 v1) (bar v1))
```

## Qualifiers

Qualifiers are a set of expressions that can be applied to the arguments of a well-formedness constraint. The horn-solver will then look for the strongest (this is the default option, though this can be configured to instead solve for weakest) set of these qualifiers that satisfy all constraints.

To declare a qualifier, use a name followed by a list of variables and an expression.

`(qualif name (variables) expression)`

Example:

```lisp
(qualif Eq ((v @a)(z @a)) (= v z)) ; This will accept any arguments of the same sort
```

## Well-formedness Constraints

A well-formedness constraint will cause the horn-solver to search for a set of qualifiers that can be assigned to the arguments while satisfying all constraints.

To declare a well-formedness constraint, use a $ prefixed name followed by a list of variables.

`(wf $name (variables))`

Example:

```lisp
(wf $k0 ((v0 Int)(v1 Int)))
```

## Horn Constraints

A horn constraint contains a logical implication that you wish to verify. Any number of horn constraints can be checked, and the solver will search for a simultaneous solution to all of them.

`(constraint (forall (variables) (=> expression expression)))`

[Example:](https://github.com/connerirwin/musfix/tree/master/test/sample/gfp00.msmt)

```lisp
(qualif Pos ((v Int)) (<= 0 v))

(wf $k0 ((v0 Int)))

(constraint
  (forall ((v1 Int))
   (=> ($k0 v1)
       (< 0 (+ v1 1)))))
```

## Example Files

[Sorts, Functions, Qualifiers](https://github.com/connerirwin/musfix/tree/master/test/sample/nadia.msmt)

[Distinct Constants](https://github.com/connerirwin/musfix/tree/master/test/pos/lit00.msmt)
