# Debugging using GHCi

To set a breakpoint

    :break identifier
    :break [module] line [column]

To set program arguments

    :set args arguments_to_main

Then run with tracing enabled

    :trace main

More details [here](https://downloads.haskell.org/~ghc/7.4.1/docs/html/users_guide/ghci-debugger.html)

# Debugging using Trace

To debug haskell code with print statements, you must first `import Debug.Trace`. This will allow the use of the trace function, which prints output in pure code. [For more details](http://hackage.haskell.org/package/base-4.11.1.0/docs/Debug-Trace.html#v:trace) check out hoogle, which is a great tool for looking up haskell documentation online.

Musfix includes two debug printing utility functions defined in Syntax.hs to make writing trace statements faster.

`debugOut` can be wrapped around any value that you want to print with parenthesis, and your program will still run and compile because it doesn't consume the value.

`debugOutMsg` works very similarly, but also takes a string as an argument that the value is displayed after.
