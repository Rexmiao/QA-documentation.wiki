### User Manual
 We provide a step-by-step user manual here.
##### 1. Divide Whole Slide Images into image tiles
Open *cli* folder and use *extract_tiles_from_wsi_openslide.py* to divide WSI into smaller tiles
```
 cd quick_annotator\cli
 python extract_tiles_from_wsi_openslide.py 
```
##### 2. Open terminal, go to QA's directory
```
cd quick_annotator
python QA.py
``` 
##### 3. Open Chrome, go to
```
http://localhost:5555
```
The user could change the portnumber in the *config.ini* file.
##### 4. Create a new project, add images to the project
<div align="center">
    <img src="images/UserManual_CreateProject.gif"/>
</div>

##### 5. Follow instruction on the page: Make Patches, (Re)train Model 0, Embed Patches, View Embedding
The image shows that the user is waiting when QA trains for the [AutoEncoder](http://hawking.case.edu:3030/deeplearning/quick_annotator/blob/master/wiki.md#retrain-model-0)
<div align="center">
    <img src="images/UserManual_Make_Patches.png"/>
</div>

##### 6. Go to Embed Page table, hover over a dot, and direct to annotation page to make annotation
User can also just decide where to annotate by moving selection square in the annotation page.
##### 7. Make annotation and upload them to training set
<div align="center">
    <img src="images/UserManual_Embed_Direct.gif"/>
</div>

##### 8. Train a classifier, and then check prediction results when the model is ready
As red arrow shows, user click on *Retrain Dl From base* to train a new model.

As blue arrow points, the prediction result is *red*, indicating that prediction layer is not available since there is 
no model available.

see [Navigation Bar](http://hawking.case.edu:3030/deeplearning/quick_annotator/blob/master/wiki.md#-navigation-bar)

<div align="center">
    <img src="images/UserManual_Ready_To_Train.png"/>
</div>

#### 9. Select a patch from the image, import the deep learning output, and modify based on that.
<div align="center">
    <img src="images/UserManual_Review_Revise_Accept.gif"/>
</div>

#### 10. Repeat 6-9.

#### 11. Download DL model, output or annotation files by clicking Download in the top menu bar.

