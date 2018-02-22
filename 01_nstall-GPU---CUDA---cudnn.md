# Install GPU + CUDA + cudnn

I'm using **ubuntu16.04** + **GTX950m** + **CUDA8.0** + **cudnn5.0**

## Install GPU driver
I'm using **nvidia-387 driver**. Checking which driver is better on your machine try `ubuntu-drivers devices`. Also check whather if the driver can be used for Caffe, and CUDA.
``` 
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt-get update
sudo apt-get purge nvidia*
sudo apt-get install nvidia-387
sudo reboot
``` 
`nvidia-smi` to check GPU is install

## Install CUDA 8.0
download .beb on nvedia website
```
cd ~/Download
sudo dpkg -i cuda-repo-ubuntu1604_8.0.61-1_amd64.deb
sudo apt-get update
sudo apt-get install cuda-8.0
```
check CUDA is install
```
export PATH=/usr/local/cuda-8.0/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda-8.0/lib64\${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
cd
cuda-install-samples-8.0.sh
cd ~/jccuda~/jccuda/NVIDIA_CUDA-8.0_Samples/bin/x86_64/linux/release
./deviceQuery
./bandwidthTest
nvcc --version
```

## Install cudnn 5.0
Download cuDNN v5 (May 27, 2016), for CUDA 8.0 on nvedia website
```
cd Download
tar -zxvf cudnn-8.0-linux-x64-v5.0-ga.tgz
sudo cp -P include/cudnn.h /usr/include
sudo cp -P lib64/libcudnn* /usr/lib/x86_64-linux-gnu/
sudo chmod a+r /usr/lib/x86_64-linux-gnu/libcudnn*

cd /usr/local/cuda/lib64/
sudo rm -rf libcudnn.so libcudnn.so.5
sudo ln -s libcudnn.so.5.0.5 libcudnn.so.5
sudo ln -s libcudnn.so.5 libcudnn.so
```
check cudnn is install

download cuDNN v5 Code Samples
```
tar -zxvf cudnn-sample-v5.tgz
cd mnist CUDNN
make -j
./mnistCUDNN

```