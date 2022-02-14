Using a multi-frame approach to classify the action for temporal movements, we have four categories: sitting, standing up, seated and standed.

# How_to_use
1. Ggenerate n_frames files(Generate an n_frame for each 12 frame folder)
```
python utils/n_frames_ucf101_hmdb51.py
```
2. Generate json files(Generate json file for train test TXT)
```
python utils/ucf101_json.py
```

3. Training in Winbus dataset

train:
```
python main4winbus_train.py
```
test:
```
python main4winbus_test.py
```
# file path

1. Ggenerate n_frames files
```
action_classification
        └── jpg_video_directory
                 ├── class 1
                        ├── Fragment 1
                                 ├── frame_image_1.jpg
                                          :
                                          :
                                 └── frame_image_n.jpg
                                 :
                                 :
                        └── Fragment n
                        :
                        :
                 └── class n

```
2.Generate json files
```
action_classification
        └── annotation_dir_path
                 ├── classInd.txt
                 ├── trainlist0{}.txt
                 ├── testlist0{}.txt
                 └── ucf101_0{}.json
```
3.Training and Test
```
action_classification
        ├── datasets
                 ├── traindata
                        └── winbus-06-2RoHf
                                 ├── class 1
                                        ├── Fragment 1
                                                ├── frame_image_1.jpg
                                                          :
                                                          :
                                                └── frame_image_n.jpg
                                                :
                                                :
                                        └── Fragment n
                                        :
                                        :
                                 └── class n
                 └── testdata
                        └── winbus-06-2RoHf
                                 ├── class 1
                                        ├── Fragment 1
                                                ├── frame_image_1.jpg
                                                          :
                                                          :
                                                └── frame_image_n.jpg
                                                :
                                                :
                                        └── Fragment n
                                        :
                                        :
                                 └── class n
        └── results
               ├── opts.json
               └── best.pth
```
# Dataset
- Dataset of sitting example 
- Data have 4 class sitting, standing up, seated and standed
- Use YOLOv5 or other object detection model to crop the picture
- Downlaod from [here](https://github.com/richardkuo1999/Passenger-Action-Recognition/wiki/action_classification)
<img width="200" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/image_00001.jpg">
<img width="200" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/image_00002.jpg">
<img width="200" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/image_00003.jpg">
<img width="200" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/image_00004.jpg">
<img width="200" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/image_00005.jpg">
<img width="200" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/image_00006.jpg">
<img width="200" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/image_00007.jpg">
<img width="200" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/image_00008.jpg">
<img width="200" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/image_00009.jpg">
<img width="200" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/image_00010.jpg">
<img width="200" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/image_00011.jpg">
<img width="200" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/image_00012.jpg">
<img width="200" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/image_00013.jpg">
<img width="200" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/image_00014.jpg">
<img width="200" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/image_00015.jpg">
<img width="200" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/image_00016.jpg"></a>

# Results

Results is json form.
have 4 class sitting, standing up, seated and standed
