# Welcome to ICP_11 Wiki!

## Details of the Group: 
### Mobile ICP_4:
<br>ICP Group number : 23 
<br>Names : Shravya Sri Kanchi, Lakshmi Manjusha Namburi.
<br>Email : skff4@umsystem.edu , mnb2v@umsystem.edu.

### Partner Details : 
<br>Partner Name : Lakshmi Manjusha Namburi
<br>Partner Email : mnb2v@umsystem.edu

## Given Task :  For this ICP we have been asked to do the following tasks for the Android hardware:
* Maps: from the given source code modify the LocationActivityclass to display the user's current location with a marker on the map
* Camera: Modify the CameraActivityclass to capture the image
* Audio (microphone): Modify the AudioRecordingActivityclass to record and reply to the audio.
* Storage:Modify the StorageActivityclass to store and display the stored text

### Description about the given Tasks: 
#### In this ICP we were asked to access hardware components of the android system like Location, camera, microphone and Storage.
* The MainActivity.java file contains four buttons related to the four hardware components. If we click on any of the button then we will be redirected to the corresponding java class. 
* **Location** : In order to get the user's current location we need to obtain maps and location so we have generated the Google maps API token and placed them in the strings.xml as well as in the androidmanifest.xml file. After that  requested the ACCESS_FINE_LOCATION(permission for GPS provider) and ACCESS_COARSE_LOCATION(permission for network provider)  to obtain the user's current location. 
* **Camera** : we have made changes to the ACTION_IMAGE_CAPTURE function so that when the user clicks on the camera button the camera app will be opened and captures the image. 
* **Audio** : When the users clicks on start recording the microphone needs to be enabled so that the audio is recorded by giving the permission and invoking the respective start and stop recording methods.
* **Storage** : The StorageActivity.java file contains save and load methods to save the notes entered by the user.

### The below screen shots are the code snippets for this application:
#### Code snippet for xml files : 
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2011/Main_xml.PNG)
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2011/Camera_xml.PNG)
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2011/Location_xml.PNG)
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2011/Storage_xml.PNG)
#### Code snippet for MainActivity : 
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2011/Mainpage_code.PNG)
#### Code snippet for Location Task: 
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2011/Location_xml.PNG)
#### Code snippet for Camera Task : 
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2011/Camera_code.PNG)
#### Code snippet for Audio Task : 
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2011/Audio_code.PNG)
#### Code snippet for Storage Task :
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2011/Storage_code.PNG)

## Description of how the  Application works:
* Initially the Home Screen has four buttons "Locate Me, Take Photo, Record, Storage" where the user clicks on one of the buttons to perform the respective actions.
* when the user clicks on Locate Me button, he will be redirected to the page where the maps is displayed with user's respective location. 
* When the user clicks on Take photo button, the camera app will be opened and the image will be captured and displayed.
* When the user clicks on Record button, The screen will be redirected to another screen where we see two buttons start recording and stop playing. once the user clicks on start recording button the audio will be recorded through microphone and when he clicks on stop recording and the clicks on start playing button the audio will be played.
* When the user clicks on Storage button, the user needs to enter the text to be stored in the empty file provided and he/she needs to click on the save button. To see the stored text he/she needs to click on the open button and the text will be displayed.

### Below are the screenshots of the output for the Mobile application: 

#### The below is the screenshot of the Home screen of the  Application: 
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2011/Homepage.PNG)

#### The below is the screenshot of the Location Task :
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2011/Location.PNG)

#### The below is the screenshot of the Camera Task :
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2011/Camera.PNG)

#### The below is the screenshots of the Audio Task : 
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2011/Audio1.PNG)
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2011/Audio2.PNG)

#### The below is the screenshots of the Storage Task : 
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2011/Storage1.PNG)
![](https://github.com/shravyakanchi/Assignment_1/blob/main/Documentation/ICP%20-%2011/Storage2.PNG)










