Combination multi-frame, single-frame and bounding box to classify the action and calculate the number of people.

# How_to_use
1. action detection

   Input image size 1280*720

   The detection result is in the 'detres' folder
```
python detect.py
```
2. Rating Accuracy(AP)
```
compute_mAP.py
```


# file path

1. action detection
```
action_detection
        ├── data
              ├── obj.names
              ├── obj.data
              ├── test.txt
              ├── cam1-10-low 
              └── cam2-10-hf-low
        ├── cfg
              └── yolov3-spp-1cls.cfg
        ├── weights
              ├── pose_classification weight
              ├── bb_match weight
              └── action_classification weight
        ├── output1
        ├── output2
        └── detres

```
2.Rating Accuracy
```
action_detection
        ├── detres
              ├── sit.txt
              ├── sitting.txt
              ├── stand.txt
              └── standing.txt
        ├── computeMap
              ├── cam1-10_frameap
                       ├── Ground True.xml 1
                                  :
                                  :
                       └── Ground True.xml n
              ├── cache
              └── filenames.txt

```

# Dataset
- Dataset of sitting example 
- Data have 4 class sitting, standing up, seated and standed
- Use YOLOv5 or other object detection model to crop the picture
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
