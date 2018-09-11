# Wishlist

Possible future directions for research, as well as things that would be cool to do with just a *little* bit more time.

## Hooking into Liquid Haskell

In addition to exporting .msmt files from liquid-fixpoint, it would be nice to be able to feed the results of the horn-solver back into Liquid-Haskell. It seems as if Liquid Haskell reads from files, so this shouldn't be *too* difficult.

## Benchmarking

The greatest-fixpoint horn solver that musfix uses by default is theoretically more expensive to compute than the least fixpoint solver currently in use by liquid-fixpoint. Setting up solid benchmarking comparing the least-fixpoint and greatest-fixpoint modes of musfix on various files would be a good start. Additionally, it would be interesting to compare the performance with that of liquid-fixpoint. After all, if the performance is much worse than liquid-fixpoint, it wouldn't be practical to switch horn-solvers.

## Inferring Function Preconditions

The initial reason that this project got started was with the eventual goal of inferring function preconditions to cut down on the amount of manual annotation required for Liquid Haskell. Suitable test files need to be found and run to verify that this actually works. Once the liquid-fixpoint translation unit is completely working, this should only require stripping the preconditions from existing tests.