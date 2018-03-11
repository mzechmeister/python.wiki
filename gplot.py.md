# gplot.py

[gplot.py](../../blob/master/gplot.py) is a small script.

## Quick start
```python
from gplot import *
gplot([1,2,0,4,3.5], 'w l')
```
### More examples
chained settings
```python
gplot.mxtics().mytics()
```
All gnuplot ```set ...``` are supported.
```python
gplot.splot('sin(x)/x*sin(y)/y')
```

### Other gnuplot wrappers:
1. [gnuplot-py](https://sourceforge.net/p/gnuplot-py/code/HEAD/tree/trunk/) (similar syntax)
2. https://pypi.python.org/pypi/PyGnuplot
3. https://github.com/jfindlay/gp.py
4. https://github.com/fzenke/gpwrap


