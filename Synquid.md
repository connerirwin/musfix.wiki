# Running Synquid Tests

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