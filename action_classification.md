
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
     python main4winbus_test.
```
# file path

1. Ggenerate n_frames files
```
action_classification
├── jpg_video_directory
         └── class 1
                └── Fragment 1
                         └── frame_image_1.jpg
                                  :
                                  :
                         └── frame_image_n.jpg
                └── Fragment n
                :
                :
         └── class n

```
2.Generate json files
```
jdf-test
├── config.json
├── html
     └── index.html
├── js
     └── a.js
     └── b.js
├── css
     └── style.css
     └──  i
          └── icon.png
```
3.Training and Test
```
jdf-test
├── config.json
├── html
     └── index.html
├── js
     └── a.js
     └── b.js
├── css
     └── style.css
     └──  i
          └── icon.png
```
# Dataset


# Results
	
