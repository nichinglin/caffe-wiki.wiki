## Download Caffe Folder with Git
``` 
git clone https://github.com/nichinglin/caffe.git
```
## Edit the configuration file of Caffe
```
cd caffe
cp Makefile.config.example Makefile.config
```
Open the Makefile.config in yout favourite text editor
``` py
# GPU (using CPU please comment USE_CUDNN := 1)
USE_CUDNN := 1
# CPU (using GPU please comment CPU_ONLY := 1)
CPU_ONLY := 1
CUDA_DIR := /usr/local/cuda
CUDA_ARCH := -gencode arch=compute_20,code=sm_20 \
        -gencode arch=compute_20,code=sm_21 \
        -gencode arch=compute_30,code=sm_30 \
        -gencode arch=compute_35,code=sm_35 \
        -gencode arch=compute_50,code=sm_50 \
        -gencode arch=compute_52,code=sm_52 \
        -gencode arch=compute_60,code=sm_60 \
        -gencode arch=compute_61,code=sm_61 \
        -gencode arch=compute_61,code=compute_61
BLAS := atlas
// python 2.7
PYTHON_INCLUDE := /usr/include/python2.7 \
                /usr/lib/python2.7/dist-packages/numpy/core/include \
                /usr/local/lib/python2.7/dist-packages/numpy/core/include
PYTHON_LIB := /usr/lib
WITH_PYTHON_LAYER := 1
INCLUDE_DIRS := $(PYTHON_INCLUDE) /usr/local/include /usr/include/hdf5/serial/
LIBRARY_DIRS := $(PYTHON_LIB) /usr/local/lib /usr/lib /usr/lib/x86_64-linux-gnu/hdf5/serial/
BUILD_DIR := build
DISTRIBUTE_DIR := distribute
TEST_GPUID := 0
Q ?= @
```
## Install python dependencies
```
cd ~/caffe/python
for req in $(cat requirements.txt); do pip install $req; done
pip install -r requirements.txt
```

## Run build
```
cd ~/caffe
make all
make test
make runtest
make pycaffe
```
you might see `passed` at the end.
## Testing import Caffe
```
python
import Caffe
```
If you didn'y get any error when importing Caffe. You are good to start.