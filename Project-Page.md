In *Project Page*, users could create their own projects with proper descriptions. 

![Project_Page_UI](images/Project_Page_UI.png)

The users could view *Creation date&time*, *number of images*, *model iteration number*, and *number of annotated objects* in the project:

- Creation date&time：Quick Annotator data base records the creation time and date of the project. *Creation data&time* helps users to manage projects in QA better.
- \# of images: *\# of images* tells user the number of images uploaded in the project.
- Model iteration \#: After uploading images and making annotations, the user could train a clssifier that gives suggestions of annotations. *Model iteration \#*, N, indicates the N<sup>th</sup> the deep learning model that the user has trained when N > 0. "N = 0" indicates that an autoencoder is available for the project, 
while "N = -1" indicates that an autoencoder has not been initialized. See more about [autoencoder](https://github.com/Rexmiao/QA-documentation/wiki/Image-List-Page#retrain-model-0).
- Object #: *Object #* indicates the number of annotated objects in th project level. 

Here is an animation show how a user create a new project in Quick Annotator.
![Create_Project](images/Create_Project.gif)
