# gplot.py

[gplot.py](../blob/master/gplot.py) is a small and powerful standalone script.

## Install
```
wget https://raw.githubusercontent.com/mzechmeister/python/master/gplot.py
python -c "import setuptools; setuptools.setup(name='gplot')" develop --user
```

## Quick start
```python
from gplot import *
gplot([1,2,0,4,3.5], 'w l')
```
### More examples
Add another curve to the plot
```python
gplot+('sin(x)')
```

Chained settings
```python
gplot.mxtics().mytics(2)
```
All gnuplot ```set ...``` are supported.

Define gnuplot variables
```python
gplot.var(a=1, b=4.5, c='a+4*b', c='"city"')
```
Two dimensional plots:
```python
gplot.splot('sin(x)/x*sin(y)/y')
```

### Other gnuplot wrappers:
1. [gnuplot-py](https://sourceforge.net/p/gnuplot-py/code/HEAD/tree/trunk/) (for a few attributes similar syntax, not maintained anymore? 2011)
2. [PyGnuplot](https://github.com/benschneider/PyGnuplot) or https://pypi.python.org/pypi/PyGnuplot
3. https://github.com/jfindlay/gp.py
4. https://github.com/fzenke/gpwrap
5. https://github.com/kookma/Pyla
6. https://github.com/acorbe/autogpy

Highlight summary of gplot.py:
* python2 and python3 and Jupyter (see [demo](https://github.com/mzechmeister/python/blob/master/gplot_demo.ipynb))
* gnuplot 4.6 and gnuplot 5
* attribute methods for all set commands
* chained settings


