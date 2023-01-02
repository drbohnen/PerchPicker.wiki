**Welcome to the PerchPicker wiki!**

PerchPicker is a MATLAB program designed to automate cataloging American Silver Perch (Bairdiella chrysoura) calls in passive acoustic datasets. 

![image](https://user-images.githubusercontent.com/56642536/210232691-acc4d4b5-7f94-49ad-8843-69d8136c6d65.png)

The approach presented here for the automated cataloging of silver perch vocalization involves three main steps: (1) detection of candidate sounds of interest, (2) extraction of relevant acoustic features from the sounds, and (3) binary classification of the sounds based on these features.  


Installation: 
1.  Place the PerchPicker folder in your MATLAB path 
2.  Install the ResNET50 model in MATLAB 

    -> In MATLAB, try opening the Add-Ons Explorer (in the Home tab of the Toolstrip, see the Environment section.)
    -> In the Add-Ons Explorer, search for "resnet-50".
    -> Open the "Deep Learning Toolbox Model for ResNet-50 Network" page in the search results.
    -> Click the Install button.

**Using Perch Picker**

**1.** Load a sample of passive acoustic data, apply pressure corrections and resample at 24,000 Hz. 