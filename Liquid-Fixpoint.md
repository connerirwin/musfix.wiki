Check out the sister repo to this project [here](https://github.com/connerirwin/liquid-fixpoint/tree/musfix-export).

# Exporting Tests

To make converting all of the test cases from liquid-fixpoint to the .msmt format for use with musfix, a [helpful script](https://github.com/connerirwin/liquid-fixpoint/blob/musfix-export/export_musfix.sh) has been included in that repository. It assumes that the liquid-fixpoint directory and musfix directory are adjacent, and will automatically put all of the files in the correct location for musfix.

All of the auto generated files with be named *.msmt_ so as not to accidentally overwrite your correct test files. To add a test to the golden suite, simply change the file extension to .msmt and then next time tests are run, it will be added automatically.