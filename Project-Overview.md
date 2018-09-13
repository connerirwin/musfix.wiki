This is an overview of the project setup, and is not meant to be extensive. Rather, this should help guide you to the correct module, which contains more detailed documentation at the top of the file.

# [app/](https://github.com/connerirwin/musfix/tree/master/app/)

This directory only contains the Main module.

### [app/Main.hs](https://github.com/connerirwin/musfix/tree/master/app/Main.hs)
This module contains `main :: IO ()` and serves as the program entry. It parses command-line input using the optparse-applicative library.

# [src/Language/](https://github.com/connerirwin/musfix/tree/master/src/Language/)

## [src/Language/SMT/](https://github.com/connerirwin/musfix/tree/master/src/Language/SMT/)

This directory contains the files necessary for reading in .msmt files and then calling the fixpoint solver.

### [src/Language/SMT/MultiKeyMap.hs](https://github.com/connerirwin/musfix/tree/master/src/Language/SMT/MultiKeyMap.hs)

This is a custom data structure that functions like a map, but allows multiple keys to reference the same value. It doesn't contain all of the methods defined in [Data-Map-Lazy](http://hackage.haskell.org/package/containers-0.6.0.1/docs/Data-Map-Lazy.html), so probably shouldn't be released as a stand-alone package. It is used for handling the resolution of polymorphic types in the resolver.

### [src/Language/SMT/Parser.hs](https://github.com/connerirwin/musfix/tree/master/src/Language/SMT/Parser.hs)

This module contains all of the lisp parsing rules for the .msmt file format.

### [src/Language/SMT/Resolver.hs](https://github.com/connerirwin/musfix/tree/master/src/Language/SMT/Resolver.hs)

This module resolve the sorts of Formulas and creates the qualifier map.

### [src/Language/SMT/Solve.hs](https://github.com/connerirwin/musfix/tree/master/src/Language/SMT/Solve.hs)

This is the entry point to the fixpoint solver.

### [src/Language/SMT/Syntax.hs](https://github.com/connerirwin/musfix/tree/master/src/Language/SMT/Syntax.hs)

This contains declarations of the main data types all gathered into one convenient place.

## [src/Language/Synquid/](https://github.com/connerirwin/musfix/tree/master/src/Language/Synquid/)

This contains all of the files that actually compose the fixpoint solver. For the most part, these files are identical to their corresponding files in the master branch of the [Synquid repository](https://bitbucket.org/nadiapolikarpova/synquid). The exception to this are the map literals, which were ported from the Synquid security branch.

# [test/](https://github.com/connerirwin/musfix/tree/master/test/)

This contains various subdirectories containing translations of the tests for liquid fixpoint, mirroring the directory setup in liquid-fixpoint. For more details, checkout the [wiki](wiki/Liquid-Fixpoint)

### [test/MusfixTests.hs](https://github.com/connerirwin/musfix/tree/master/test/MusfixTests.hs)

This file is the testing harness for musfix.
