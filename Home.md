## LoL Overlay System

### Project description:

This application, as the name suggest, works like an overlay for Client of a popular game League of Legends. Before each round of a game, all players must enter an avatar or hero selection screen called Champion Select. Players collect certain points for playing each hero which is represented by Champion Level. Players can also get rewards if the reward is available on a certain hero. That information was not natively displayed in League Client up until version 12.23.1 and left players to remember or write that information down. This application solved those problems by displaying the requested data on top of League Client. League Client with overlay system is shown in the picture below. Numbers and chest icons near the champion icons are the result of this application. In addition to reward availability this application shows the hero mastery level and progression in that level. (Images are from the last version and will be updated shortly)

The latest version 2.0 release notes are available [here](https://github.com/TheRealHuzy/LoL-Overlay-System/releases/tag/v2.0.0).

<p align="center">
  <img src="https://raw.githubusercontent.com/TheRealHuzy/LoL-Overlay-System/main/Images/OverlayPicture01.png" />
</p>

This application can be download from [here](https://github.com/TheRealHuzy/LoL-Overlay-System/releases/download/v2.0.0/LoL.Overlay.System.v2.zip).

If you need any help with setting this up there is a [setup page](https://github.com/TheRealHuzy/LoL-Overlay-System/wiki/Setup) for additional information and setup steps.

If you want to update from version 1 you can follow the guide steps described [here](https://github.com/TheRealHuzy/LoL-Overlay-System/releases/tag/v2.0.0) at the end titled Manual update.


***


### Features
* displaying champion level, level progression and available chest information for all champions in champion select screen
* enabling/disabling each separate display feature as per users need
* automated data update upon new game version
* adaptive resolution change
* automated pause and overlay hiding when League Client is not the active window
* automated starting of League Client
* automated Application closing when League Client is closed
* easy setup which requires only Summoner Name (Player Display Name) and Riot API key
* fast data swapping for entered Summoner Names
* easy exit and restart from system tray or overlay itself
* customizable number and chest picture assets
* manual overlay pause and resume

***

The debug version contains IronOcr for character recognition which cannot be used outside of Visual Studio Environment.
If you know how to use raw Tesseract or any other C# OCR and are willing to help please contact me so I can push these features up from debug. (huzjakivan.cro@gmail.com)

### Debug only features
* automated summoner name character recognition in setup and options
* automated stand by overlay mode when League Client is not in champion select

### Limitations
* adaptive resolution change works up till resolution 1600x900 (the largest available for 1920x1080 displays)  
there is no way for me to test the application beyond this resolution
* Riot API key for developers which everyone can get is valid for only 24 hours  
the application will ask for another API key when the current one becomes invalid
* OpenCV library can recognize similarity between black image in League Client and some of the hero images so the unnecessary overlay
flash until the League Client data is loaded can happened, can be avoided with OCR working
* works fully on ARAM game mode for which it was developed, for other game modes, data for selected heroes is displayed while those
in the middle scroll section do not have permanent positions leading to their data not being shown until they are selected
* application uses Windows API so it will not work on other operating systems

***

### Libraries
* Emgu.CV - image recognition >> cross platform .Net wrapper to the OpenCV image processing library
* Emgu.CV.Bitmap  - turning Bitmap to Emgu Image - extention to convert Bitmap to and from Emgu objects
* RiotSharp - calling Riot API >> C# wrapper for the Riot Games API 
* IronOcr - character recognition >> library for C# and VB.NET containing highly optimized Tesseract 5 OCR
* Class ScreenCapture - capturing images on active window >> class can be found [here](https://www.developerfusion.com/code/4630/capture-a-screen-shot/)  
Author: [James Crowley](https://www.developerfusion.com/profile/james%20crowley/)

### Assets
* [number images](https://www.clipartmax.com/middle/m2i8G6Z5A0m2Z5A0_numbers-font-tattoo-design-cool-number-fonts/)
* [chest image](https://www.flaticon.com/free-icon/treasure_1007303?term=chest&page=1&position=32&page=1&position=32&related_id=1007303&origin=tag)
* loading screen - no trace of it online, I do not own it

### Additional info
This application was not build on a single run from start to finish, rather there are 7 other applications that were build for testing various aspects of this application's features. The applications were build to test Riot API, capturing the screen, web requesting and rescaling images for comparison, merging images, image comparison, functioning overlay and approximated location points generation for various resolutions. Of those applications three have a potential to be useful outside of this project. They can be found in [DevelopmentApps](https://github.com/TheRealHuzy/LoL-Overlay-System/tree/main/DevelopmentApps) folder.

***

## (MergeImageApp) Merge Image Application
This application is the result of the LoL Client version 12.23.1 which introduced new problems to the way the LOS application was designed to handle image recognition. Arrows overlaying champion image displayed the presence of availability for changing the champion with the other player. Before said update the swap indicator was on the bottom right side of the champion image and did not interfere with the champion recognition.

I would admit that I went a little overboard with this application in what was really needed for me to update the LOS application but any further similar problems that LoL Client may introduce will be fixed much faster. The main use of this application is that it overlays two images and the user can adjust the position, scale and location of the second image with no quality loss besides the obvious resolution change.

If you ever used Photoshop, you know that scaling the image down and then back up will result in loss of quality. That is not the case with this little application which always uses the reference to the originally imported image and adjusts other parameters accordingly. This is not a brag, just a lift in worry department if you happen to have experience in this kind of software.
<p align="center">
  <img src="https://raw.githubusercontent.com/TheRealHuzy/LoL-Overlay-System/main/Images/OverlayPicture07.PNG" />
</p>

### Tips
* importing another second image while retain all the applied options
* information panel in the middle displays all information regarding the second picture including size deviation, x and y position change and opacity
* beware that the opacity information treats the imported opacity as 100% so if the imported image has some level of opacity, that will be treated as 100%
* retain scale offset checkbox is an option which will treat the import of another second picture to either remain the same relative size or same relative position
* allow quality loss checkbox is an option which will allow or disallow scaling beyond the original image resolution
* set default buttons are there to set a predefined values to the second image, the current state cannot be saved as a preset but it is easily changed in the code
* save buttons are more problem specific where I would import all images from certain folder, overlay the first image with second and its options and then save it to another file, this can also be changed in the code easily
* the most simple "Save" button would probably be the most of use to any other user since it only saves the current image displayed on the right

***

## (CMSApp) Certainty Measure System Application
Application is very useful because it allows testing of various inputs and understanding of how the OpenCV works. Upon clicking the show similarity button it shows some percentages which I called Certainty and Similarity. The measurement that was used in project is Certainty which is more reliable for comparing images that are not the original and cropped image.
<p align="center">
  <img src="https://raw.githubusercontent.com/TheRealHuzy/LoL-Overlay-System/main/Images/OverlayPicture02.PNG" />
</p>

### Tips
* first image must always be larger then then the second because the second image is being searched in the first one
* you can setup only one of the **Find Match** buttons to the folder where you have your picture set, I used more of them because it sped up the testing
* button **Find Match** will only show certainty stats
* button **Show Similarity** will compare two selected images and show all the stats if available
* pressing **Show Similarity** the second time will display a red rectangle which will highlight the area where the second selected image is found in the first one

***

## (CCW) Capture Current Window Application
This is a simple application which uses ScreenCapture mentioned in the libraries section to capture the active window and then crop that picture into defined pieces. Application was used for collecting data for comparison since that same data would be later used in the final application. The main League of Legends game mode for which this application was developed is ARAM (All Random All Mid) which needs 15 positions. You can see that after the first bottom picture all of them have black bars at the bottom which was later corrected since one of the uses of this app in development was to test the cutting positions.
<p align="center">
  <img src="https://raw.githubusercontent.com/TheRealHuzy/LoL-Overlay-System/main/Images/OverlayPicture03.png" />
</p>

### Tips
* make sure that the window that you plan to capture is not minimized before clicking **Capture**
* current setup is set and looking for league of legends window but it can be easily changed in code
* all shown pictures can be saved for personal testing with the second shown application

***

### Additional images

<p align="center">
  <img src="https://raw.githubusercontent.com/TheRealHuzy/LoL-Overlay-System/main/Images/OverlayPicture06.png" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/TheRealHuzy/LoL-Overlay-System/main/Images/OverlayPicture04.png" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/TheRealHuzy/LoL-Overlay-System/main/Images/OverlayPicture05.png" />
</p>