# How to install CenterNet with latest pytorch

## Requirement
- CUDA>=10.x

## Install

1. [optional] Create installation directory

    ```
    mkdir centernet-install
    cd centernet-install
    ```

1. [optional] Install [venv](https://docs.python.org/3/library/venv.html)

    ```
    sudo apt install python3-venv
    
    python3 -m venv .
    . bin/activate
    ```

1. Clone CenterNet

    ```
    git clone https://github.com/xingyizhou/Centernet.git
    cd Centernet
    CN_HOME=$PWD
    pip install -r requirements.txt
    ```

1. Build nms

    ```
    cd src/lib/external
    python setup.py build_ext --inplace
    ```

1. Clone and build original DCN2

    ```
    cd $CN_HOME/src/lib/models/networks
    rm -rf DCNv2
    git clone https://github.com/CharlesShang/DCNv2.git
    cd DCNv2
    
    # Replace line 11
    sed -i '11s/^.*$/THCState *state = at::globalContext().lazyInitCUDA();/' src/cuda/dcn_v2_cuda.cu 
    
    pip install torch
    pip install torchvision
    python setup.py build develop
    ```

1. Download coco model

    Code below is a sample to download *ctdet_coco_dla_2x*.  
    Other models are available [here](https://github.com/xingyizhou/CenterNet/blob/master/readme/MODEL_ZOO.md).

    ```
    # ctdet_coco_dla_2x
    curl -Lo $CN_HOME/models/ctdet_coco_dla_2x.pth https://drive.google.com/uc?id=1pl_-ael8wERdUREEnaIfqOV_VF2bEVRT
    ```

1. [optional] Run demo

    ```
    cd $CN_HOME/src
    python demo.py ctdet --demo ../images/17790319373_bd19b24cfc_k.jpg --load_model ../models/ctdet_coco_dla_2x.pth --debug 2
    ```

## See also
https://github.com/xingyizhou/CenterNet/issues/7
