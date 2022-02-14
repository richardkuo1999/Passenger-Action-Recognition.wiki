Using a single-frame approach to classify the action, we have two categories: seated and standed.

# How_to_use

1. Training in Winbus dataset

train:
```
python train.py
```
test:
```
python test.py
```
# file path

3.Training and Test
Train :
```
pose_classification
        ├── data
              ├── obj.data
              ├── obj.names
              ├──train_1203-1.txt
              ├──val_winbus_bag1.txt
              └──labeled_winbus
                        ├──cam1
                             └──cam1-GH010034-1_labeled_000
                                           ├──image 1.jpg
                                           ├──ground true 1.txt
                              camera (1)            :
                                                    :
                                           ├──image n.jpg
                                           └──ground true n.txt

                        └──cam2
                             └──cam2-GH010218-1_labeled_000
                                           ├──image 1.jpg
                                           ├──ground true 1.txt
                              camera (2)            :
                                                    :
                                           ├──image n.jpg
                                           └──ground true n.txt
        ├── weights
              ├── best.pt
              └── best.pt
        └── cfg
             └── yolov3-spp-1cls.cfg
```
Test :
```
pose_classification
        ├── data
             ├── obj.data
             ├── obj.names
             └── actstand2
                     ├── frame_image_1.jpg
                                :
                                :
                     └── frame_image_n.jpg
        ├── weights
              └── best.pt
        └── output
              ├── result image.jpg
              ├── class  1 bounding box.txt
                            :
                            :
              └── class  n bounding box.txt
        └── cfg
             └── yolov3-spp-1cls.cfg
```

# Dataset
- Dataset example 
- Use  YOLOv5 to YOLOv5 or other object detection model to crop the picture
- Download from here ([minbus](https://vision.ee.ccu.edu.tw/bus/WinBus.rar),[Bus look down](https://vision.ee.ccu.edu.tw/bus/Chiayi_Bus_look_down.rar),[Bus side view](https://vision.ee.ccu.edu.tw/bus/Chiayi_Bus_side_view.rar).)
<img width="200" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/cam1-GH010034 0001.jpg">
<img width="200" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/cam2-GH010218 0001.jpg">
<img width="200" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/cam1-GH010034 0008.jpg">
<img width="200" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/cam2-GH010218 0008.jpg"></a>

# Results

Results is bounding box coordinate(txt) and detect results(jpg).
have 2 class seated and standed
