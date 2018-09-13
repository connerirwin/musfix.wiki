This is an overview of the project setup, and is not meant to be extensive. Rather, this should help guide you to the correct module, which contains more detailed documentation at the top of the file.

# [app/](https://github.com/connerirwin/musfix/tree/master/app/)

This directory only contains the Main module.

### [app/Main.hs](https://github.com/connerirwin/musfix/tree/master/app/Main.hs)
This module contains `main :: IO ()` and serves as the program entry. It parses command-line input using the optparse-applicative library.

# [src/Language/](https://github.com/connerirwin/musfix/tree/master/src/Language/)

## [src/Language/SMT/](https://github.com/connerirwin/musfix/tree/master/src/Language/SMT/)

This directory contains the files necessary for reading in .msmt files and then calling the fixpoint solver.

## [src/Language/SMT/MultiKeyMap.hs](https://github.com/connerirwin/musfix/tree/master/src/Language/SMT/MultiKeyMap.hs)

## [src/Language/Synquid/](https://github.com/connerirwin/musfix/tree/master/src/Language/Synquid/)

This contains all of the files that actually compose the fixpoint solver. For the most part, these files are identical to their corresponding files in the master branch of the [Synquid repository](https://bitbucket.org/nadiapolikarpova/synquid). The exception to this are the map literals, which were ported from the Synquid security branch.

# [test/](https://github.com/connerirwin/musfix/tree/master/test/)

