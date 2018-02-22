## matpoltlib error
Running  ```python -c "import caffe"``` get error below.
```
Traceback (most recent call last):
 File "<stdin>", line 1, in <module>
 File "/home/lin/caffe/python/caffe/__init__.py", line 1, in <module>
   from .pycaffe import Net, SGDSolver, NesterSolver, AdaGradSolver, RMSPropSolver, AdaDeltaSolver, AdamSolver, NCCL, Timer
 File "/home/lin/caffe/python/caffe/pycaffe.py", line 15, in <module>
      .
      .
      .
 File "/home/lin/.local/lib/python2.7/site-packages/skimage/_shared/_geometry.py, line 4, in <module>
  from matplotlib import path, transforms
 File "/home/lin/.local/lib/python2.7/site-packages/matplotlib/__init__.py, line 124, in <module>
  from . import cbook
```
#### Solution
If you got error message when running below's text

```python -c "import matplotlib; print(matplotlib.__version__)"```

Your **matplotlib** has something wrong. Please uninstall and reinstall matplotlib using pip uninstall/ install.
```
pip uninstall matplotlib
pip install matplotlib
```