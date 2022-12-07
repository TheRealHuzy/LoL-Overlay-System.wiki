## LoL Overlay System

### Project description:

This application, as the name suggest, works like an overlay for Client of a popular game League of Legends. Before each round of a game, all players must enter an avatar or hero selection screen called Champion Select. Players collect certain points for playing each hero which is represented by Champion Level. Players can also get rewards if the reward is available on a certain hero. That information is not natively displayed in League Client and leaves players to remember or write that information down. This application solves those problems by displaying the requested data on top of League Client. League Client with overlay system is shown in the picture below. White numbers and chest icons are the result of this application.

#### ! Important Disclaimer !
As of LoL version 12.23.1 which was released on 7.12.2022. champions on the side besides a player's one no longer display stats if you can swap champions with the other player. See details [here](https://github.com/TheRealHuzy/LoL-Overlay-System/wiki/Disclaimer-description). I will try to find a workaround and release an update when I find some time for it. If the chest display feature was your main use case of this application, you no longer need it because LoL Client itself now displays that information. You can find details about it [here](https://www.youtube.com/watch?v=SEHW3GWkHoc).

<p align="center">
  <img src="https://raw.githubusercontent.com/TheRealHuzy/LoL-Overlay-System/main/Images/OverlayPicture01.png" />
</p>

This application can be download from [here](https://github.com/TheRealHuzy/LoL-Overlay-System/blob/main/LOS%20download/LoL%20Overlay%20System.zip).

If you need any help with setting this up there is a [setup page](https://github.com/TheRealHuzy/LoL-Overlay-System/wiki/Setup) for additional information and setup steps.


***


### Features
* displaying champion level for all champions in champion select screen
* displaying available chest for all champions in champion select screen
* automated data update upon new game version
* adaptive resolution change
* automated pause and overlay hiding when League Client is not the focused window
* easy setup which requires only Summoner Name (Player Display Name) and Riot API key
* fast data swapping for entered Summoner Names
* automated starting of League Client
* automated Application closing when League Client is closed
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
This application was not build on a single run from start to finish, rather there are 6 other applications that were build for testing various aspects of this application's features. The applications were build to test Riot API, capturing the screen, web requesting and rescaling images for comparison, image comparison, functioning overlay and approximated location points generation for various resolutions. Of those applications two have a potential to be useful outside of this project. They can be found in [DevelopmentApps](https://github.com/TheRealHuzy/LoL-Overlay-System/tree/main/DevelopmentApps) folder.

***

## CMSApp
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

## CCWApp
This is a simple application which uses ScreenCapture mentioned in the libraries section to capture the active window and then crop that picture into defined pieces. Application was used for collecting data for comparison since that same data would be later used in the final application. The main League of Legends game mode for which this application was developed is ARAM (All Random All Mid) which needs 15 positions. You can see that after the first bottom picture all of them have black bars at the bottom which was later corrected since one of the uses of this app in development was to test the cutting positions.
<p align="center">
  <img src="https://raw.githubusercontent.com/TheRealHuzy/LoL-Overlay-System/main/Images/OverlayPicture03.png" />
</p>

### Tips
* make sure that the window that you plan to capture is not minimized before clicking **Capture**
* current setup is set and looking for league of legends window but it can be easily changed in code
* all shown pictures can be saved for personal testing with the first shown application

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