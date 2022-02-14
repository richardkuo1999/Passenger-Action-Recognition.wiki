Using camera 1 bounding box information to predict camera 2 bounding box place.
# How_to_use
     python pattern_match_v5.py
# file path
```
bb_match
    ├── dataset
         ├── winbus_train.txt         //Train_dataset(camera 1)
         ├── winbus_train_2.txt       //Train_dataset(camera 2)
         ├── winbus_test.txt          //Test_dataset (camera 1)
         └── winbus_test_2.txt        //Test_dataset (camera 2)
    ├── results
         ├── results_train.txt
         └── results.txt
    └── weight
         └── best.pth
```
# Dataset

- x center, y center, weight, height is YOLO Format
- Data is person in the camera 1 and camera 2 bounding box coordinate（YOLO Format）
- Train and Test data example
- Download from [here](https://github.com/richardkuo1999/Passenger-Action-Recognition/wiki/bb_match)
<img width="850" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/dataset.PNG"></a>

|Image Number |camera 1 x center|camera 1 y center|camera 1 weight|camera 1 height|camera 2 x center  |camera 2 y center |camera 2 weight  |camera 2 height 
|---                    |---  |---    |---    |---    |---    |---    |---    |---
|0  |0.4983  |0.1089  |0.1934  |0.2164  |0.5142  |0.2112  |0.2892  |0.4178
|0  |0.8253  |0.2092  |0.3502  |0.4171  |0.3169  |0.1115  |0.1982  |0.2217
|1  |0.5065  |0.1082  |0.1919  |0.2151  |0.5268  |0.2086  |0.3103  |0.4158
|1  |0.8038  |0.1964  |0.3931  |0.3914  |0.3230  |0.1368  |0.1675  |0.2724
|2  |0.8131  |0.1921  |0.3746  |0.3829  |0.2507  |0.1368  |0.2751  |0.2724

# Results
	
- Results data example

<img width="850" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/Results.PNG"></a>

|epoch   |val loss |mean iou |iou > 0.1 |iou > 0.3 |iou > 0.5 |train iou > 0.5 |lr 
|---                    |---  |---    |---    |---    |---    |---    |---    
|0	|0.0036       |0.5855       |0.9990       |0.9852       |0.7490       |0.6150       |0.0979746
|1	|0.0029       |0.5822       |0.9993       |0.9836       |0.7349       |0.7392       |0.0920627
|2	|0.0031       |0.6036       |0.9990       |0.9859       |0.8289       |0.7852       |0.082743
|3	|0.0026       |0.6112       |0.9993       |0.9888       |0.8201       |0.7771       |0.0707708
|4	|0.0024       |0.6390       |0.9993       |0.9911       |0.8628       |0.7988       |0.0571157