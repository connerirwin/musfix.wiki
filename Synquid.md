# Merging Synquid to use musfix

https://bitbucket.org/nadiapolikarpova/synquid/src/musfix-import/

# Running Synquid Tests

## Setup

1. Make and __install__ Synquid

```
stack build && stack install
```

2. Install python 2.7

3. Install [pip](https://pypi.org/project/pip/)

```
apt install python-pip
pip install --upgrade pip

```

4. Install [colorama](https://pypi.org/project/colorama/)

```
pip install colorama
```

5. Run the test script

```
cd test/
python run_tests.py
```

## Command Line options

Usage:

```
run_tests.py [-h] [--synquid SYNQUID] [--unit] [--check] [--synt]
                    [--sections [{.,sygus,rbt,AVL,all} [{.,sygus,rbt,AVL,all} ...]]]
                    [--demo]
```

Available options:

```
  -h, --help            show this help message and exit
  --synquid SYNQUID     synquid command
  --unit                run unit tests
  --check               run type checking tests
  --synt                run synthesis tests
  --sections [{.,sygus,rbt,AVL,all} [{.,sygus,rbt,AVL,all} ...]]
                        which synthesis tests to run
  --demo                run demo tests
```

To regenerate the oracle files (golden testing), simply delete them and they will be regenerated next run.