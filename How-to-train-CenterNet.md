# How to train CenterNet


## COCO
- Download the images (2017 Train, 2017 Val, 2017 Test) from [coco website](http://cocodataset.org/#download).
- Download annotation files (2017 train/val and test image info) from [coco website](http://cocodataset.org/#download). 
- Place the data (or create symlinks) to make the data folder like:

  ~~~
  ${CenterNet_ROOT}
  |-- data
  `-- |-- coco
      `-- |-- annotations
          |   |-- instances_train2017.json
          |   |-- instances_val2017.json
          |   |-- person_keypoints_train2017.json
          |   |-- person_keypoints_val2017.json
          |   |-- image_info_test-dev2017.json
          |-- train2017
          |-- val2017
          `-- test2017
  ~~~

## Train
~~~
python3 src/main.py ctdet --exp_id coco_dla --batch_size 32 --master_batch 15 --lr 1.25e-4  --gpus 0,1
~~~
## Evaluate
~~~
python3 src/test.py ctdet --exp_id coco_dla --keep_res --load_model ./models/ctdet_coco_dla_2x.pth
~~~
### Test Image
~~~
python3 src/demo.py ctdet --demo ./images/16004479832_a748d55f21_k.jpg --load_model ./models/ctdet_coco_dla_2x.pth
~~~