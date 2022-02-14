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
- Dataset example 
- Data have 4 class sitting, standing up, seated and standed
-  Using [pose_classification Dataset ](https://github.com/richardkuo1999/Passenger-Action-Recognition/wiki/pose_classification) and [action_classification Dataset](https://github.com/richardkuo1999/Passenger-Action-Recognition/wiki/action_classification).
<img width="200" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/cam1-GH010034 0001.jpg">
<img width="200" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/cam2-GH010218 0001.jpg">
<img width="200" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/cam1-GH010034 0008.jpg">
<img width="200" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/cam2-GH010218 0008.jpg"></a>

# Results
action_detection Results is
sit.txt, sitting.txt, stand.txt,standing.txt
|image name |confidence score|voc xmin|voc ymin|voc xmax|voc ymax
|---                    |---  |---    |---    |---    |---
|cam1-10_0211 |0.404509 |206 |0   |573 |260 
|cam1-10_0219 |0.576619 |309 |281 |660 |719 
|cam1-10_0220 |0.808982 |317 |280 |659 |718 
|cam1-10_0221 |0.885666 |321 |282 |660 |719 
|cam1-10_0222 |0.893215 |314 |282 |660 |719 

<img width="850" src="https://github.com/richardkuo1999/Passenger-Action-Recognition/blob/main/readme_wiki_picture/action_detection.PNG"></a>
