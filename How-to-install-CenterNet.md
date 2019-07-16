# How to install CenterNet
1. install cocoapi

~~~
# COCOAPI=/path/to/clone/cocoapi
git clone https://github.com/cocodataset/cocoapi.git $COCOAPI
cd $COCOAPI/PythonAPI
~~~

after replacing python with python3 in `makefile`,

~~~
make
python3 setup.py install --user
~~~

2. clone centernet
~~~
CenterNet_ROOT=/path/to/clone/CenterNet
git clone https://github.com/xingyizhou/CenterNet $CenterNet_ROOT
~~~

3. install the requirements
~~~
pip3 install -r requirements.txt
~~~

4. install cffi
~~~
pip3 install cffi
~~~

5. install **old** pytorch and torchvision
~~~
pip3 install torchvision==0.2.1
pip3 install torch==0.4.1
~~~

6. install nvcc
~~~
sudo apt install nvidia-cuda-toolkit
~~~

7. compile deformable convolutional
~~~
cd $CenterNet_ROOT/src/lib/models/networks/DCNv2
~~~

after replacing python with python3 in `make.sh`,

~~~
./make.sh
~~~

8. compile NMS
~~~
cd $CenterNet_ROOT/src/lib/external
~~~

after replacing python with python3 in `makefile`,

~~~
make
~~~

9. download a model
dwonload a model from https://drive.google.com/open?id=1pl_-ael8wERdUREEnaIfqOV_VF2bEVRT and move them to `$CenterNet_ROOT/models/`